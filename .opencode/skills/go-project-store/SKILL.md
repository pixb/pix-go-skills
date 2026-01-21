---
name: go-project-store
description: Store layer patterns including Driver interface, Store wrapper, caching, and migration - the structural foundation for database operations
---

# Store Layer - Structural Foundation

## Overview

Store layer separates **structural code** (required patterns) from **business code** (model-specific implementations).

## Directory Structure

```
store/
├── store.go              # Store wrapper (STRUCTURAL)
├── driver.go             # Driver interface (STRUCTURAL)
├── cache.go              # Cache implementation (STRUCTURAL)
├── migrator.go           # Migration system (STRUCTURAL)
├── model.go              # Base types (STRUCTURAL)
├── {model}.go            # Model definitions + Store methods (BUSINESS)
├── db/
│   ├── db.go             # Driver factory (STRUCTURAL)
│   ├── sqlite/           # SQLite CRUD (BUSINESS)
│   ├── mysql/            # MySQL CRUD (BUSINESS)
│   └── postgres/         # PostgreSQL CRUD (BUSINESS)
├── migration/            # SQL migrations (BUSINESS)
│   ├── sqlite/
│   │   ├── LATEST.sql    # Full schema for fresh installs
│   │   ├── 0.21/
│   │   │   ├── 00__add_column.sql
│   │   │   └── 01__rename_table.sql
│   │   └── 0.22/
│   │       ├── 00__add_table.sql
│   │       └── 01__add_index.sql
│   ├── mysql/
│   └── postgres/
└── seed/                 # Demo data (BUSINESS)
    └── sqlite/
        └── 01__demo_data.sql
```

---

# PART A: Structural Code

## 1. Store Wrapper

**Purpose**: Central cache manager, delegates to Driver, handles migration.

```go
// store.go
type Store struct {
    driver  Driver
    profile *profile.Profile

    cacheConfig          cache.Config
    instanceSettingCache *cache.Cache
    userCache            *cache.Cache
    userSettingCache     *cache.Cache
}

func New(driver Driver, profile *profile.Profile) *Store {
    cacheConfig := cache.Config{
        DefaultTTL:      10 * time.Minute,
        CleanupInterval: 5 * time.Minute,
        MaxItems:        1000,
    }
    return &Store{
        driver:               driver,
        profile:              profile,
        cacheConfig:          cacheConfig,
        instanceSettingCache: cache.New(cacheConfig),
        userCache:            cache.New(cacheConfig),
        userSettingCache:     cache.New(cacheConfig),
    }
}

func (s *Store) GetDriver() Driver { return s.driver }

func (s *Store) Close() error {
    s.instanceSettingCache.Close()
    s.userCache.Close()
    s.userSettingCache.Close()
    return s.driver.Close()
}
```

## 2. Driver Interface

**Purpose**: Abstract database operations, supports multiple drivers.

```go
// driver.go
type Driver interface {
    // Lifecycle
    GetDB() *sql.DB
    Close() error
    IsInitialized(ctx context.Context) (bool, error)

    // User model - pattern: Create/Get/List/Update/Delete
    CreateUser(ctx context.Context, create *User) (*User, error)
    UpdateUser(ctx context.Context, update *UpdateUser) (*User, error)
    ListUsers(ctx context.Context, find *FindUser) ([]*User, error)
    DeleteUser(ctx context.Context, delete *DeleteUser) error

    // Memo model (same CRUD pattern)
    CreateMemo(...)

    // ... other models with same pattern
}
```

## 3. Base Types

```go
// model.go
type RowStatus string

const (
    RowStatusNormal   RowStatus = "NORMAL"
    RowStatusArchived RowStatus = "ARCHIVED"
    RowStatusDeleted  RowStatus = "DELETED"
)

type InstanceSettingKey int32
```

## 4. Cache Implementation

**Purpose**: In-memory LRU cache with TTL and eviction.

```go
// cache.go
type Cache struct {
    mu     sync.RWMutex
    items  map[any]any
    config Config
    stopCh chan struct{}
}

// Methods: New(), Get(), Set(), Delete(), Close()
```

## 5. Driver Factory

```go
// db/db.go
func NewDBDriver(profile *profile.Profile) (store.Driver, error) {
    switch profile.Driver {
    case "sqlite":  return sqlite.NewDB(profile)
    case "mysql":   return mysql.NewDB(profile)
    case "postgres": return postgres.NewDB(profile)
    default:        return nil, fmt.Errorf("unsupported driver: %s", profile.Driver)
    }
}
```

## 6. Migration System (Detailed)

**Purpose**: Schema versioning, embedded migrations, atomic execution.

### 6.1 Embed Directives

```go
// migrator.go

// Embed all migration files (directory and subdirectories)
// These files are compiled into the binary
//go:embed migration
var migrationFS embed.FS

// Embed seed files for demo data
//go:embed seed
var seedFS embed.FS
```

### 6.2 Constants

```go
// migrator.go

const (
    // MigrateFileNameSplit separates version number from description
    // Example: "01__add_user_description.sql" -> split = "__"
    MigrateFileNameSplit = "__"

    // LatestSchemaFileName is used for fresh installations
    LatestSchemaFileName = "LATEST.sql"

    // defaultSchemaVersion handles old installations
    defaultSchemaVersion = "0.0.0"

    // Mode constants
    modeProd = "prod"
    modeDemo = "demo"
)
```

### 6.3 Migration Flow

```go
// migrator.go

// Migrate is the main entry point for database migration
func (s *Store) Migrate(ctx context.Context) error {
    // Step 1: preMigrate - Check if DB is initialized
    if err := s.preMigrate(ctx); err != nil {
        return errors.Wrap(err, "failed to pre-migrate")
    }

    // Step 2: Apply migrations based on mode
    switch s.profile.Mode {
    case modeProd:
        if err := s.migrateProd(ctx); err != nil {
            return err
        }
    case modeDemo:
        if err := s.seed(ctx); err != nil {
            return errors.Wrap(err, "failed to seed")
        }
    }
    return nil
}
```

### 6.4 Pre-Migrate (Fresh Install)

```go
// preMigrate checks if this is a fresh installation
func (s *Store) preMigrate(ctx context.Context) error {
    initialized, err := s.driver.IsInitialized(ctx)
    if err != nil {
        return errors.Wrap(err, "failed to check if database is initialized")
    }

    if !initialized {
        // Fresh installation - apply full schema from LATEST.sql
        filePath := s.getMigrationBasePath() + LatestSchemaFileName
        bytes, err := migrationFS.ReadFile(filePath)
        if err != nil {
            return errors.Wrapf(err, "failed to read latest schema file: %s", filePath)
        }

        tx, err := s.driver.GetDB().Begin()
        if err != nil {
            return errors.Wrap(err, "failed to start transaction")
        }
        defer tx.Rollback()

        if err := s.execute(ctx, tx, string(bytes)); err != nil {
            return errors.Wrapf(err, "failed to execute latest schema")
        }

        if err := tx.Commit(); err != nil {
            return errors.Wrap(err, "failed to commit latest schema")
        }
    }

    if s.profile.Mode == modeProd {
        if err := s.checkMinimumUpgradeVersion(ctx); err != nil {
            return err
        }
    }

    return nil
}
```

### 6.5 Production Migration (Incremental)

```go
// migrateProd applies incremental migrations between versions
func (s *Store) migrateProd(ctx context.Context) error {
    instanceBasicSetting, err := s.GetInstanceBasicSetting(ctx)
    if err != nil {
        return errors.Wrap(err, "failed to get instance basic setting")
    }

    currentSchemaVersion, err := s.GetCurrentSchemaVersion()
    if err != nil {
        return errors.Wrap(err, "failed to get current schema version")
    }

    // Prevent downgrade
    if !isVersionEmpty(instanceBasicSetting.SchemaVersion) &&
       version.IsVersionGreaterThan(instanceBasicSetting.SchemaVersion, currentSchemaVersion) {
        return errors.Errorf("cannot downgrade schema from %s to %s",
            instanceBasicSetting.SchemaVersion, currentSchemaVersion)
    }

    // Apply migrations if needed
    if isVersionEmpty(instanceBasicSetting.SchemaVersion) ||
       version.IsVersionGreaterThan(currentSchemaVersion, instanceBasicSetting.SchemaVersion) {
        if err := s.applyMigrations(ctx, instanceBasicSetting.SchemaVersion, currentSchemaVersion); err != nil {
            return errors.Wrap(err, "failed to apply migrations")
        }
    }

    return nil
}

// applyMigrations executes migration files between versions
func (s *Store) applyMigrations(ctx context.Context, fromVersion, toVersion string) error {
    pattern := fmt.Sprintf("%s*/*.sql", s.getMigrationBasePath())
    filePaths, err := fs.Glob(migrationFS, pattern)
    if err != nil {
        return errors.Wrap(err, "failed to read migration files")
    }

    sort.Strings(filePaths)

    tx, err := s.driver.GetDB().Begin()
    if err != nil {
        return errors.Wrap(err, "failed to start transaction")
    }
    defer tx.Rollback()

    for _, filePath := range filePaths {
        fileVersion, err := s.getSchemaVersionOfMigrateScript(filePath)
        if err != nil {
            return errors.Wrap(err, "failed to get schema version")
        }

        if version.IsVersionGreaterThan(fileVersion, fromVersion) &&
           version.IsVersionGreaterOrEqualThan(toVersion, fileVersion) {
            bytes, err := migrationFS.ReadFile(filePath)
            if err != nil {
                return errors.Wrapf(err, "failed to read: %s", filePath)
            }

            if err := s.execute(ctx, tx, string(bytes)); err != nil {
                return errors.Wrapf(err, "failed to execute: %s", filePath)
            }
        }
    }

    if err := tx.Commit(); err != nil {
        return errors.Wrap(err, "failed to commit")
    }

    return s.updateCurrentSchemaVersion(ctx, toVersion)
}
```

### 6.6 Schema Version Management

```go
// GetCurrentSchemaVersion returns version from latest migration file
func (s *Store) GetCurrentSchemaVersion() (string, error) {
    currentVersion := version.GetCurrentVersion(s.profile.Mode)
    minorVersion := version.GetMinorVersion(currentVersion)

    pattern := fmt.Sprintf("%s%s/*.sql", s.getMigrationBasePath(), minorVersion)
    filePaths, err := fs.Glob(migrationFS, pattern)
    if err != nil {
        return "", errors.Wrap(err, "failed to read migration files")
    }

    sort.Strings(filePaths)

    if len(filePaths) == 0 {
        return fmt.Sprintf("%s.0", minorVersion), nil
    }

    return s.getSchemaVersionOfMigrateScript(filePaths[len(filePaths)-1])
}

// getSchemaVersionOfMigrateScript extracts version from file path
// Path: "migration/sqlite/0.21/01__add_column.sql" -> returns "0.21.2"
func (s *Store) getSchemaVersionOfMigrateScript(filePath string) (string, error) {
    if strings.HasSuffix(filePath, LatestSchemaFileName) {
        return s.GetCurrentSchemaVersion()
    }

    normalizedPath := filepath.ToSlash(filePath)
    elements := strings.Split(normalizedPath, "/")
    minorVersion := elements[len(elements)-2]

    filename := elements[len(elements)-1]
    rawPatchVersion := strings.Split(filename, MigrateFileNameSplit)[0]
    patchVersion, err := strconv.Atoi(rawPatchVersion)
    if err != nil {
        return "", errors.Wrapf(err, "invalid migration filename: %s", filename)
    }

    return fmt.Sprintf("%s.%d", minorVersion, patchVersion+1), nil
}

// updateCurrentSchemaVersion stores the version in database
func (s *Store) updateCurrentSchemaVersion(ctx context.Context, version string) error {
    setting, err := s.GetInstanceBasicSetting(ctx)
    if err != nil {
        return errors.Wrap(err, "failed to get instance basic setting")
    }
    setting.SchemaVersion = version

    _, err = s.UpsertInstanceSetting(ctx, &storepb.InstanceSetting{
        Key: storepb.InstanceSettingKey_BASIC,
        Value: &storepb.InstanceSetting_BasicSetting{BasicSetting: setting},
    })
    return err
}

func isVersionEmpty(v string) bool {
    return v == "" || v == defaultSchemaVersion
}
```

### 6.7 Execute SQL

```go
// execute runs a SQL statement within a transaction
func (*Store) execute(ctx context.Context, tx *sql.Tx, stmt string) error {
    _, err := tx.ExecContext(ctx, stmt)
    return err
}
```

### 6.8 Demo Data Seeding

```go
// seed populates database with demo data (demo mode only)
func (s *Store) seed(ctx context.Context) error {
    if s.profile.Driver != "sqlite" {
        return nil
    }

    pattern := fmt.Sprintf("%s*.sql", s.getSeedBasePath())
    filenames, err := fs.Glob(seedFS, pattern)
    if err != nil {
        return errors.Wrap(err, "failed to read seed files")
    }

    sort.Strings(filenames)

    tx, err := s.driver.GetDB().Begin()
    if err != nil {
        return errors.Wrap(err, "failed to start seed transaction")
    }
    defer tx.Rollback()

    for _, filename := range filenames {
        bytes, err := seedFS.ReadFile(filename)
        if err != nil {
            return errors.Wrapf(err, "failed to read: %s", filename)
        }
        if err := s.execute(ctx, tx, string(bytes)); err != nil {
            return errors.Wrapf(err, "failed to execute: %s", filename)
        }
    }

    return tx.Commit()
}

func (s *Store) getMigrationBasePath() string {
    return fmt.Sprintf("migration/%s/", s.profile.Driver)
}

func (s *Store) getSeedBasePath() string {
    return fmt.Sprintf("seed/%s/", s.profile.Driver)
}
```

### 6.9 Version Check (Prevent Old Upgrades)

```go
// checkMinimumUpgradeVersion prevents upgrading from very old versions
func (s *Store) checkMinimumUpgradeVersion(ctx context.Context) error {
    setting, err := s.GetInstanceBasicSetting(ctx)
    if err != nil {
        return errors.Wrap(err, "failed to get instance basic setting")
    }

    if !isVersionEmpty(setting.SchemaVersion) &&
       version.IsVersionGreaterOrEqualThan(setting.SchemaVersion, "0.22.0") {
        return nil
    }

    if !isVersionEmpty(setting.SchemaVersion) {
        currentVersion, _ := s.GetCurrentSchemaVersion()
        return errors.Errorf("Installation too old. Upgrade to v0.25.3 first.\nCurrent: %s, Target: %s",
            setting.SchemaVersion, currentVersion)
    }

    return nil
}
```

### 6.10 Driver Interface for Initialization

```go
// Driver interface requires this method
type Driver interface {
    // IsInitialized checks if database has any tables
    IsInitialized(ctx context.Context) (bool, error)
    // ... other methods
}

// SQLite implementation
func (d *DB) IsInitialized(ctx context.Context) (bool, error) {
    var count int
    err := d.db.QueryRowContext(ctx, `
        SELECT COUNT(*) FROM sqlite_master
        WHERE type='table' AND name NOT LIKE 'sqlite_%'
    `).Scan(&count)
    return count > 0, err
}
```

---

# PART B: Business Code Patterns

## Model Definition Pattern

```go
// store/user.go
type User struct {
    ID int32
    RowStatus
    CreatedTs int64
    UpdatedTs int64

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
    // ... other optional fields
}

type FindUser struct {
    ID        *int32
    RowStatus *RowStatus
    Username  *string
    Role      *Role
    Filters   []string  // CEL expressions
    Limit     *int
}

type DeleteUser struct { ID int32 }
```

## Store Methods Pattern (with Caching)

```go
// store/user.go
func (s *Store) CreateUser(ctx context.Context, create *User) (*User, error) {
    user, err := s.driver.CreateUser(ctx, create)
    if err != nil { return nil, err }
    s.userCache.Set(ctx, string(user.ID), user)
    return user, nil
}

func (s *Store) GetUser(ctx context.Context, find *FindUser) (*User, error) {
    if find.ID != nil {
        if cached, ok := s.userCache.Get(ctx, string(*find.ID)); ok {
            if user, ok := cached.(*User); ok { return user, nil }
        }
    }
    list, err := s.ListUsers(ctx, find)
    if err != nil { return nil, err }
    return list[0], nil
}

func (s *Store) DeleteUser(ctx context.Context, delete *DeleteUser) error {
    if err := s.driver.DeleteUser(ctx, delete); err != nil { return err }
    s.userCache.Delete(ctx, string(delete.ID))
    return nil
}
```

## SQLite CRUD Pattern

```go
// store/db/sqlite/user.go
func (d *DB) CreateUser(ctx context.Context, create *store.User) (*store.User, error) {
    stmt := `
        INSERT INTO user (`username`, `role`, `email`, `nickname`, `password_hash`, `avatar_url`)
        VALUES (?, ?, ?, ?, ?, ?)
        RETURNING id, created_ts, updated_ts, row_status
    `
    err := d.db.QueryRowContext(ctx, stmt,
        create.Username, create.Role, create.Email,
        create.Nickname, create.PasswordHash, create.AvatarURL,
    ).Scan(&create.ID, &create.CreatedTs, &create.UpdatedTs, &create.RowStatus)
    return create, err
}

func (d *DB) UpdateUser(ctx context.Context, update *store.UpdateUser) (*store.User, error) {
    set, args := []string{}, []any{}
    if v := update.Nickname; v != nil {
        set = append(set, "`nickname` = ?")
        args = append(args, *v)
    }
    // ... other fields

    args = append(args, update.ID)
    query := fmt.Sprintf(`UPDATE user SET %s WHERE id = ? RETURNING *`, strings.Join(set, ", "))

    user := &store.User{}
    err := d.db.QueryRowContext(ctx, query, args...).Scan(
        &user.ID, &user.Username, &user.Role, &user.Email,
        &user.Nickname, &user.CreatedTs, &user.UpdatedTs, &user.RowStatus,
    )
    return user, err
}
```

## Migration File Pattern

### LATEST.sql (Complete Schema for Fresh Install)

```sql
-- store/migration/sqlite/LATEST.sql

CREATE TABLE system_setting (
    name TEXT NOT NULL UNIQUE,
    value TEXT NOT NULL,
    description TEXT NOT NULL DEFAULT ''
);

CREATE TABLE user (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
    updated_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
    row_status TEXT NOT NULL DEFAULT 'NORMAL',
    username TEXT NOT NULL UNIQUE,
    role TEXT NOT NULL DEFAULT 'USER',
    email TEXT NOT NULL DEFAULT '',
    nickname TEXT NOT NULL DEFAULT '',
    password_hash TEXT NOT NULL,
    avatar_url TEXT NOT NULL DEFAULT '',
    description TEXT NOT NULL DEFAULT ''
);

CREATE INDEX idx_user_created_ts ON user(created_ts);
CREATE INDEX idx_user_row_status ON user(row_status);

CREATE TABLE memo (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    uid TEXT NOT NULL UNIQUE,
    creator_id INTEGER NOT NULL,
    created_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
    updated_ts BIGINT NOT NULL DEFAULT (strftime('%s', 'now')),
    row_status TEXT NOT NULL DEFAULT 'NORMAL',
    content TEXT NOT NULL DEFAULT '',
    visibility TEXT NOT NULL DEFAULT 'PRIVATE',
    pinned INTEGER NOT NULL DEFAULT 0,
    payload TEXT NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_memo_created_ts ON memo(created_ts);
CREATE INDEX idx_memo_creator_id ON memo(creator_id);
```

### Incremental Migration File

```sql
-- store/migration/sqlite/0.21/00__add_user_description.sql
ALTER TABLE user ADD COLUMN description TEXT NOT NULL DEFAULT '';
```

```sql
-- store/migration/sqlite/0.22/00__add_memo_relation.sql
CREATE TABLE memo_relation (
    memo_id INTEGER NOT NULL,
    related_memo_id INTEGER NOT NULL,
    type TEXT NOT NULL,
    UNIQUE(memo_id, related_memo_id, type)
);

CREATE INDEX idx_memo_relation_memo_id ON memo_relation(memo_id);
```

## Seed File Pattern (Demo Data)

```sql
-- store/seed/sqlite/01__demo_data.sql

INSERT INTO user (id, username, role, nickname, password_hash)
VALUES(1, 'demo', 'HOST', 'Demo User', '$2a$10$c.slEVgf5b/3BnAWlLb/vOu7VVSOKJ4ljwMe9xzlx9IhKnvAsJYM6');

INSERT INTO memo (id, uid, creator_id, content, visibility, pinned)
VALUES(1, 'welcome001', 1, '# Welcome to Memos!', 'PUBLIC', 1);

INSERT INTO system_setting (name, value)
VALUES ('MEMO_RELATED', '{"enableComment":true,"defaultVisibility":"PUBLIC"}');
```

---

# Quick Reference

| File | Type | Purpose |
|------|------|---------|
| `store.go` | Structural | Cache wrapper, lifecycle |
| `driver.go` | Structural | Interface for CRUD operations |
| `cache.go` | Structural | In-memory cache |
| `migrator.go` | Structural | Migration system, versioning |
| `model.go` | Structural | Base types |
| `{model}.go` | Business | Model + Store methods |
| `db/db.go` | Structural | Driver factory |
| `db/sqlite/*.go` | Business | SQLite CRUD |
| `migration/driver/LATEST.sql` | Business | Complete schema |
| `migration/driver/ver/NN__*.sql` | Business | Incremental migrations |
| `seed/driver/*.sql` | Business | Demo data |

## Key Patterns

| Pattern | Description |
|---------|-------------|
| **Caching** | Store wraps Driver, adds cache ops |
| **Dynamic Updates** | Update structs use pointers |
| **Timestamps** | Unix (`int64`), not `time.Time` |
| **SQLite** | Backticks for columns |
| **RETURNING** | Get generated IDs |
| **CEL Filters** | `[]string` in Find struct |
| **Migration Flow** | preMigrate -> migrateProd -> seed |
| **Version Tracking** | Stored in system_setting |
| **Atomic Migrations** | Single transaction |

## Creating New Migration

1. **Version**: Use current minor version (e.g., `0.21`)
2. **Directory**: `store/migration/sqlite/0.21/`
3. **File**: `NN__description.sql` (NN = 00, 01, 02, ...)
4. **SQL**: ALTER TABLE or CREATE TABLE
5. **LATEST.sql**: Sync with current schema
6. **Test**: Fresh install and upgrade paths
