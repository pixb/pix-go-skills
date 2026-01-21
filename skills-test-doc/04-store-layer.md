# 测试场景 4：Store 层实现

## 测试目标

验证 AI 是否能正确实现 go-project-store skill 中的规范，包括：
- Driver 接口定义
- Store 包装器 + 缓存
- 数据库实现
- 迁移系统

## 测试提示

向 AI 发送以下请求：

```
为 test-api 项目实现 User 相关的 Store 层代码：

1. 实现 store/driver.go 中的 User 相关接口方法
2. 实现 store/user.go 中的模型定义（User, FindUser, CreateUser, UpdateUser, DeleteUser）
3. 实现 store/store.go 中的 GetUser 缓存包装
4. 实现 store/db/sqlite/user.go 中的 SQLite 实现
5. 创建 store/migration/sqlite/0.1/1__create_user_table.sql

请按照 go-project-store skill 中的规范编写代码。
```

## 预期结果

### store/user.go

```go
type User struct {
    ID        int32
    CreatedAt time.Time
    UpdatedAt time.Time
    Username  string
    Password  string
    Role      Role
    OpenID    string
    Nickname  string
    AvatarURL string
    Email     string
}

type Role int
const (RoleHost Role = 1; RoleAdmin Role = 2; RoleUser Role = 3)

type FindUser struct {
    ID *int32; Username *string; Email *string; OpenID *string; Role *Role
}

type CreateUser struct {
    Username string; Password string; Role Role; Nickname string; AvatarURL string; Email string
}

type UpdateUser struct {
    ID int32; Password *string; Nickname *string; AvatarURL *string; Email *string
}

type DeleteUser struct { ID int32 }
```

### store/driver.go

```go
type Driver interface {
    // User
    CreateUser(ctx context.Context, create *User) (*User, error)
    UpdateUser(ctx context.Context, update *UpdateUser) error
    DeleteUser(ctx context.Context, delete *DeleteUser) error
    GetUser(ctx context.Context, find *FindUser) (*User, error)
    ListUsers(ctx context.Context, find *FindUser) ([]*User, error)
    // ... other methods
}
```

### store/store.go

```go
type Store struct {
    Driver Driver
    userCache *Cache[int, *User]
    // ...
}

func (s *Store) GetUser(ctx context.Context, find *FindUser) (*User, error) {
    if find.ID != nil {
        if cached, ok := s.userCache.Get(*find.ID); ok {
            return cached, nil
        }
    }
    user, err := s.Driver.GetUser(ctx, find)
    if err != nil {
        return nil, err
    }
    if find.ID != nil {
        s.userCache.Set(*find.ID, user)
    }
    return user, nil
}
```

### store/db/sqlite/user.go

```go
func (d *DB) CreateUser(ctx context.Context, create *store.User) (*store.User, error) {
    tx, err := d.BeginTx(ctx, nil)
    if err != nil { return nil, err }
    defer tx.Rollback()

    row := tx.QueryRowContext(ctx, `
        INSERT INTO user (username, password, role, open_id, nickname, avatar_url, email)
        VALUES (?, ?, ?, ?, ?, ?, ?)
        RETURNING id, created_at, updated_at
    `, create.Username, create.Password, create.Role, create.OpenID, create.Nickname, create.AvatarURL, create.Email)

    user := &store.User{}
    return user, row.Scan(&user.ID, &user.CreatedAt, &user.UpdatedAt)
}
```

### store/migration/sqlite/0.1/1__create_user_table.sql

```sql
CREATE TABLE user (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    created_at BIGINT NOT NULL,
    updated_at BIGINT NOT NULL,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL,
    role INTEGER NOT NULL DEFAULT 3,
    open_id TEXT,
    nickname TEXT,
    avatar_url TEXT,
    email TEXT,
    description TEXT
);

CREATE INDEX idx_user_username ON user(username);
CREATE INDEX idx_user_role ON user(role);
```

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| User 模型定义完整 | ✓ |  |  |
| Find/Create/Update/Delete 结构体 | ✓ |  |  |
| Driver 接口定义 | ✓ |  |  |
| 缓存包装方法 | ✓ |  |  |
| SQLite 实现使用事务 | ✓ |  |  |
| RETURNING 子句使用 | ✓ |  |  |
| 迁移文件命名规范 | ✓ |  |  |
| 索引创建 | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 4，以下是结果：

[粘贴上述记录结果]

请根据这些结果更新 go-project-store skill。
```
