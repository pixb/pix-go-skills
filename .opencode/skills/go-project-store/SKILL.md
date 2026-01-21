---
name: go-project-store
description: Store layer including Driver interface, caching, migrations, and database implementations following memos project patterns
---

# Store Layer

## Directory Structure
```
store/
├── store.go              # Store wrapper with caching layer
├── driver.go             # Driver interface definition
├── migrator.go           # Database migration logic
├── cache.go              # Cache implementation
├── memo.go               # Memo model and store methods
├── user.go               # User model and store methods
├── activity.go           # Activity model and store methods
├── resource.go           # Resource model and store methods
├── inbox.go              # Inbox model and store methods
├── reaction.go           # Reaction model and store methods
├── db/                   # Database driver implementations
│   ├── db.go             # Driver factory (NewDBDriver)
│   ├── sqlite/
│   │   ├── sqlite.go     # SQLite driver (DB struct)
│   │   ├── id.go         # ID generation
│   │   ├── user.go       # User CRUD
│   │   ├── memo.go       # Memo CRUD
│   │   └── ...
│   ├── mysql/
│   │   ├── mysql.go      # MySQL driver
│   │   └── ...
│   └── postgres/
│       ├── postgres.go   # PostgreSQL driver
│       └── ...
├── migration/            # SQL migration files (embedded via go:embed)
│   ├── sqlite/
│   │   ├── LATEST.sql    # Current schema
│   │   ├── 0.21/
│   │   │   ├── 1__create_user_table.sql
│   │   │   └── 2__create_memo_table.sql
│   │   └── 0.22/
│   │       └── 1__add_new_column.sql
│   ├── mysql/
│   │   ├── LATEST.sql
│   │   └── ...
│   └── postgres/
│       ├── LATEST.sql
│       └── ...
└── test/
    ├── store.go          # Test utilities
    └── containers.go     # Docker containers for testing
```

## Store Structure

### store.go
```go
package store

import (
    "time"

    "github.com/usememos/memos/internal/profile"
    "github.com/usememos/memos/store/cache"
)

type Store struct {
    profile *profile.Profile
    driver  Driver

    cacheConfig cache.Config

    instanceSettingCache *cache.Cache
    userCache            *cache.Cache
    userSettingCache     *cache.Cache
}

// New creates a new instance of Store.
func New(driver Driver, profile *profile.Profile) *Store {
    cacheConfig := cache.Config{
        DefaultTTL:      10 * time.Minute,
        CleanupInterval: 5 * time.Minute,
        MaxItems:        1000,
        OnEviction:      nil,
    }

    store := &Store{
        driver:               driver,
        profile:              profile,
        cacheConfig:          cacheConfig,
        instanceSettingCache: cache.New(cacheConfig),
        userCache:            cache.New(cacheConfig),
        userSettingCache:     cache.New(cacheConfig),
    }

    return store
}

func (s *Store) GetDriver() Driver {
    return s.driver
}

func (s *Store) Close() error {
    s.instanceSettingCache.Close()
    s.userCache.Close()
    s.userSettingCache.Close()
    return s.driver.Close()
}
```

### driver.go
```go
package store

import (
    "context"
    "database/sql"
)

type Driver interface {
    GetDB() *sql.DB
    Close() error

    IsInitialized(ctx context.Context) (bool, error)

    // User model
    CreateUser(ctx context.Context, create *User) (*User, error)
    UpdateUser(ctx context.Context, update *UpdateUser) (*User, error)
    ListUsers(ctx context.Context, find *FindUser) ([]*User, error)
    DeleteUser(ctx context.Context, delete *DeleteUser) error

    // Memo model
    CreateMemo(ctx context.Context, create *Memo) (*Memo, error)
    ListMemos(ctx context.Context, find *FindMemo) ([]*Memo, error)
    UpdateMemo(ctx context.Context, update *UpdateMemo) (*Memo, error)
    DeleteMemo(ctx context.Context, delete *DeleteMemo) error

    // Activity model
    CreateActivity(ctx context.Context, create *Activity) (*Activity, error)
    ListActivities(ctx context.Context, find *FindActivity) ([]*Activity, error)

    // ... other models (Attachment, Resource, Inbox, Reaction, etc.)
}
```

## Model Definitions

### user.go
```go
package store

import "context"

type Role string

const (
    RoleHost  Role = "HOST"
    RoleAdmin Role = "ADMIN"
    RoleUser  Role = "USER"
)

func (e Role) String() string {
    switch e {
    case RoleHost:
        return "HOST"
    case RoleAdmin:
        return "ADMIN"
    default:
        return "USER"
    }
}

type RowStatus string

const (
    RowStatusNormal RowStatus = "NORMAL"
    RowStatusArchived RowStatus = "ARCHIVED"
)

type User struct {
    ID int32

    RowStatus
    CreatedTs int64
    UpdatedTs int32

    Username     string
    Role         Role
    Email        string
    Nickname     string
    PasswordHash string
    AvatarURL    string
    Description  string
}

type UpdateUser struct {
    ID int32

    UpdatedTs    *int64
    RowStatus    *RowStatus
    Username     *string
    Role         *Role
    Email        *string
    Nickname     *string
    Password     *string
    PasswordHash *string
    AvatarURL    *string
    Description  *string
}

type FindUser struct {
    ID        *int32
    RowStatus *RowStatus
    Username  *string
    Role      *Role
    Email     *string
    Nickname  *string

    Filters []string  // For complex filtering (CEL expressions)

    Limit *int
}

type DeleteUser struct {
    ID int32
}

// Store methods (with caching)
func (s *Store) CreateUser(ctx context.Context, create *User) (*User, error) {
    user, err := s.driver.CreateUser(ctx, create)
    if err != nil {
        return nil, err
    }
    s.userCache.Set(ctx, string(user.ID), user)
    return user, nil
}

func (s *Store) UpdateUser(ctx context.Context, update *UpdateUser) (*User, error) {
    user, err := s.driver.UpdateUser(ctx, update)
    if err != nil {
        return nil, err
    }
    s.userCache.Set(ctx, string(user.ID), user)
    return user, nil
}

func (s *Store) ListUsers(ctx context.Context, find *FindUser) ([]*User, error) {
    list, err := s.driver.ListUsers(ctx, find)
    if err != nil {
        return nil, err
    }
    for _, user := range list {
        s.userCache.Set(ctx, string(user.ID), user)
    }
    return list, nil
}

func (s *Store) GetUser(ctx context.Context, find *FindUser) (*User, error) {
    if find.ID != nil {
        if cache, ok := s.userCache.Get(ctx, string(*find.ID)); ok {
            if user, ok := cache.(*User); ok {
                return user, nil
            }
        }
    }
    list, err := s.ListUsers(ctx, find)
    if err != nil {
        return nil, err
    }
    if len(list) == 0 {
        return nil, nil
    }
    return list[0], nil
}

func (s *Store) DeleteUser(ctx context.Context, delete *DeleteUser) error {
    err := s.driver.DeleteUser(ctx, delete)
    if err != nil {
        return err
    }
    s.userCache.Delete(ctx, string(delete.ID))
    return nil
}
```

## SQLite Driver Implementation

### db/sqlite/user.go
```go
package sqlite

import (
    "context"
    "fmt"
    "strings"

    "github.com/pkg/errors"

    "github.com/usememos/memos/store"
)

func (d *DB) CreateUser(ctx context.Context, create *store.User) (*store.User, error) {
    fields := []string{"`username`", "`role`", "`email`", "`nickname`", "`password_hash`", "`avatar_url`"}
    placeholder := []string{"?", "?", "?", "?", "?", "?"}
    args := []any{create.Username, create.Role, create.Email, create.Nickname, create.PasswordHash, create.AvatarURL}
    stmt := "INSERT INTO user (" + strings.Join(fields, ", ") + ") VALUES (" + strings.Join(placeholder, ", ") + ") RETURNING id, description, created_ts, updated_ts, row_status"
    if err := d.db.QueryRowContext(ctx, stmt, args...).Scan(
        &create.ID,
        &create.Description,
        &create.CreatedTs,
        &create.UpdatedTs,
        &create.RowStatus,
    ); err != nil {
        return nil, err
    }
    return create, nil
}

func (d *DB) UpdateUser(ctx context.Context, update *store.UpdateUser) (*store.User, error) {
    set, args := []string{}, []any{}
    if v := update.UpdatedTs; v != nil {
        set, args = append(set, "updated_ts = ?"), append(args, *v)
    }
    if v := update.RowStatus; v != nil {
        set, args = append(set, "row_status = ?"), append(args, *v)
    }
    if v := update.Username; v != nil {
        set, args = append(set, "username = ?"), append(args, *v)
    }
    if v := update.Email; v != nil {
        set, args = append(set, "email = ?"), append(args, *v)
    }
    if v := update.Nickname; v != nil {
        set, args = append(set, "nickname = ?"), append(args, *v)
    }
    if v := update.AvatarURL; v != nil {
        set, args = append(set, "avatar_url = ?"), append(args, *v)
    }
    if v := update.PasswordHash; v != nil {
        set, args = append(set, "password_hash = ?"), append(args, *v)
    }
    if v := update.Description; v != nil {
        set, args = append(set, "description = ?"), append(args, *v)
    }
    if v := update.Role; v != nil {
        set, args = append(set, "role = ?"), append(args, *v)
    }
    args = append(args, update.ID)

    query := `
        UPDATE user
        SET ` + strings.Join(set, ", ") + `
        WHERE id = ?
        RETURNING id, username, role, email, nickname, password_hash, avatar_url, description, created_ts, updated_ts, row_status
    `
    user := &store.User{}
    if err := d.db.QueryRowContext(ctx, query, args...).Scan(
        &user.ID, &user.Username, &user.Role, &user.Email,
        &user.Nickname, &user.PasswordHash, &user.AvatarURL, &user.Description,
        &user.CreatedTs, &user.UpdatedTs, &user.RowStatus,
    ); err != nil {
        return nil, err
    }
    return user, nil
}

func (d *DB) ListUsers(ctx context.Context, find *store.FindUser) ([]*store.User, error) {
    where, args := []string{"1 = 1"}, []any{}

    if len(find.Filters) > 0 {
        return nil, errors.Errorf("user filters are not supported")
    }
    if v := find.ID; v != nil {
        where, args = append(where, "id = ?"), append(args, *v)
    }
    if v := find.Username; v != nil {
        where, args = append(where, "username = ?"), append(args, *v)
    }
    if v := find.Role; v != nil {
        where, args = append(where, "role = ?"), append(args, *v)
    }
    if v := find.Email; v != nil {
        where, args = append(where, "email = ?"), append(args, *v)
    }

    orderBy := []string{"created_ts DESC", "row_status DESC"}
    query := `
        SELECT id, username, role, email, nickname, password_hash, avatar_url, description, created_ts, updated_ts, row_status
        FROM user
        WHERE ` + strings.Join(where, " AND ") + ` ORDER BY ` + strings.Join(orderBy, ", ")
    if v := find.Limit; v != nil {
        query += fmt.Sprintf(" LIMIT %d", *v)
    }

    rows, err := d.db.QueryContext(ctx, query, args...)
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    list := make([]*store.User, 0)
    for rows.Next() {
        var user store.User
        if err := rows.Scan(
            &user.ID, &user.Username, &user.Role, &user.Email,
            &user.Nickname, &user.PasswordHash, &user.AvatarURL, &user.Description,
            &user.CreatedTs, &user.UpdatedTs, &user.RowStatus,
        ); err != nil {
            return nil, err
        }
        list = append(list, &user)
    }
    if err := rows.Err(); err != nil {
        return nil, err
    }
    return list, nil
}

func (d *DB) DeleteUser(ctx context.Context, delete *store.DeleteUser) error {
    result, err := d.db.ExecContext(ctx, `DELETE FROM user WHERE id = ?`, delete.ID)
    if err != nil {
        return err
    }
    if _, err := result.RowsAffected(); err != nil {
        return err
    }
    return nil
}
```

## Migration Files

### store/migration/sqlite/0.21/1__create_user_table.sql
```sql
CREATE TABLE user (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
    updated_ts INTEGER NOT NULL DEFAULT (strftime('%s', 'now')),
    row_status TEXT NOT NULL DEFAULT 'NORMAL',
    username TEXT NOT NULL UNIQUE,
    role TEXT NOT NULL DEFAULT 'USER',
    email TEXT NOT NULL DEFAULT '',
    nickname TEXT NOT NULL DEFAULT '',
    password_hash TEXT NOT NULL DEFAULT '',
    avatar_url TEXT NOT NULL DEFAULT '',
    description TEXT NOT NULL DEFAULT '',
    CONSTRAINT idx_user_username UNIQUE (username)
);

CREATE INDEX idx_user_created_ts ON user(created_ts);
CREATE INDEX idx_user_row_status ON user(row_status);
```

### store/migration/sqlite/LATEST.sql
```sql
-- User table
CREATE TABLE user (...);

-- Memo table
CREATE TABLE memo (...);

-- Add other tables...
```

## Cache Implementation

### cache.go
```go
package cache

import (
    "sync"
    "time"
)

type Config struct {
    DefaultTTL      time.Duration
    CleanupInterval time.Duration
    MaxItems        int
    OnEviction      func(key any, value any)
}

type Cache struct {
    mu      sync.RWMutex
    items   map[any]any
    config  Config
    stopCh  chan struct{}
}

func New(config Config) *Cache {
    c := &Cache{
        items:  make(map[any]any),
        config: config,
        stopCh: make(chan struct{}),
    }
    if c.config.DefaultTTL == 0 {
        c.config.DefaultTTL = 10 * time.Minute
    }
    if c.config.CleanupInterval == 0 {
        c.config.CleanupInterval = 5 * time.Minute
    }
    if c.config.MaxItems == 0 {
        c.config.MaxItems = 1000
    }
    go c.cleanup()
    return c
}

func (c *Cache) Get(ctx any, key string) (any, bool) {
    c.mu.RLock()
    value, ok := c.items[key]
    c.mu.RUnlock()
    return value, ok
}

func (c *Cache) Set(ctx any, key string, value any) {
    c.mu.Lock()
    c.items[key] = value
    if len(c.items) > c.config.MaxItems {
        // Simple eviction: clear all
        for k := range c.items {
            if c.config.OnEviction != nil {
                c.config.OnEviction(k, c.items[k])
            }
            delete(c.items, k)
        }
    }
    c.mu.Unlock()
}

func (c *Cache) Delete(ctx any, key string) {
    c.mu.Lock()
    delete(c.items, key)
    c.mu.Unlock()
}

func (c *Cache) Close() {
    close(c.stopCh)
}

func (c *Cache) cleanup() {
    ticker := time.NewTicker(c.config.CleanupInterval)
    defer ticker.Stop()
    for {
        select {
        case <-ticker.C:
            c.mu.Lock()
            for key, value := range c.items {
                if c.config.OnEviction != nil {
                    c.config.OnEviction(key, value)
                }
                delete(c.items, key)
            }
            c.mu.Unlock()
        case <-c.stopCh:
            return
        }
    }
}
```

## Testing Utilities

### store/test/store.go
```go
package test

import (
    "context"
    "testing"

    "github.com/usememos/memos/internal/profile"
    "github.com/usememos/memos/store"
)

func NewTestingStore(t *testing.T, ctx context.Context) *store.Store {
    t.Helper()

    driver := "sqlite"
    if env := os.Getenv("DRIVER"); env != "" {
        driver = env
    }

    prof := &profile.Profile{
        Driver: driver,
        DSN:    getDSN(t, driver),
    }

    dbDriver, err := db.NewDBDriver(prof)
    if err != nil {
        t.Fatalf("failed to create db driver: %v", err)
    }

    s := store.New(dbDriver, prof)
    resetTestingDB(t, s)
    return s
}

func getDSN(t *testing.T, driver string) string {
    t.Helper()
    switch driver {
    case "sqlite":
        f, err := os.CreateTemp("", "memos_test_*.db")
        if err != nil {
            t.Fatalf("failed to create temp file: %v", err)
        }
        return f.Name()
    case "mysql":
        return "root:password@tcp(localhost:3306)/memos_test"
    case "postgres":
        return "postgres://postgres:password@localhost:5432/memos_test?sslmode=disable"
    default:
        t.Fatalf("unsupported driver: %s", driver)
        return ""
    }
}

func resetTestingDB(t *testing.T, s *store.Store) {
    t.Helper()
    db := s.GetDriver().GetDB()
    tables := []string{"memo", "user", "resource", "activity", "system_setting", "user_setting", "inbox", "reaction"}
    for _, table := range tables {
        _, _ = db.ExecContext(context.Background(), fmt.Sprintf("DELETE FROM %s", table))
    }
}
```
