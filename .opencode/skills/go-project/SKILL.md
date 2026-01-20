---
name: go-project
description: Go project development guidelines including Echo HTTP framework, Connect RPC, buf proto management, Driver interface pattern for databases, and code conventions
---

# Go Project Development Guidelines

## Technology Stack

### HTTP Framework
- **Echo v4** (`github.com/labstack/echo/v4`)
- Key middleware: Recover, CORS, Logger, RequestID
- Patterns: Group routing, `func(c echo.Context) error` handlers

### RPC Framework
- **Connect RPC + gRPC-Gateway**
- Tool: `buf` for proto management

### Database
- **Driver Interface Pattern** (`store/driver.go`)
- Three implementations:
  - SQLite: `modernc.org/sqlite`
  - MySQL: `github.com/go-sql-driver/mysql`
  - PostgreSQL: `github.com/lib/pq`
- Migration: `store/migration/{driver}/{version}/NN__description.sql`
- Caching: TTL 10min, max 1000 items

### CLI
- **Cobra** (`github.com/spf13/cobra`)
- **Viper** (`github.com/spf13/viper`)
- Env prefix: `MEMOS_`

### Authentication
- JWT access token (stateless, 15min)
- Refresh token (long-lived, db-validated)
- PAT (personal access token, SHA-256 hash)
- Header: `Authorization: Bearer <token>`

## Protocol Buffer Configuration (buf)

### Required Files

**`proto/buf.gen.yaml`** - Code generation configuration:
```yaml
version: v2
plugins:
  - name: go
    out: gen/api/v1
    opt: go_package=github.com/usememos/memos/gen/api/v1
  - name: go-grpc
    out: gen/api/v1
    opt: go_package=github.com/usememos/memos/gen/api/v1
  - name: connect-go
    out: gen/api/v1
    opt: go_package=github.com/usememos/memos/gen/api/v1
  - name: ts
    out: ../web/src/types/proto
    opt: path=web/src/types/proto
  - name: connect-web
    out: ../web/src/types/proto
    opt: path=web/src/types/proto
```

**`proto/buf.yaml`** - Lint and breaking change detection:
```yaml
version: v2
lint:
  use:
    - DEFAULT
    - FILE_LOWER_SNAKE_CASE
  except:
    - ENUM_PASCAL_CASE
    - SERVICE_PASCAL_CASE
  ignore:
    - google
breaking:
  use:
    - FILE
```

**Directory Structure**:
```
proto/
├── buf.gen.yaml           # Required: code generation config
├── buf.yaml               # Required: lint config
├── api/v1/
│   ├── *_service.proto   # Service definitions
│   ├── resource.proto    # Resource patterns
│   └── error.proto       # Error definitions
├── google/                # Google API protos
└── gen/                   # Generated code (auto-generated)
    └── api/v1/
        ├── *.pb.go
        └── *_connect*.go
```

### Service Definition Pattern
```protobuf
syntax = "proto3";

package memos.api.v1;

option go_package = "gen/api/v1";

import "google/api/annotations.proto";
import "google/api/resource.proto";

service MemoService {
  rpc ListMemos(ListMemosRequest) returns (ListMemosResponse) {
    option (google.api.http) = {
      get: "/api/v1/memos"
    };
  }
}

message ListMemosRequest {
  ListMemosFilter filter = 1;
  int32 page_size = 2;
  string page_token = 3;
}

message ListMemosResponse {
  repeated Memo memos = 1;
  string next_page_token = 2;
}
```

### Commands
```bash
# Generate code (required after editing proto files)
cd proto && buf generate

# Lint proto files
cd proto && buf lint

# Check breaking changes against main
cd proto && buf breaking --against .git#main
```

## Server Directory Structure

```
server/
├── server.go              # Server initialization, Echo setup, background runners
├── auth/                  # Authentication logic
│   ├── authenticator.go   # Token validation (JWT, PAT, Refresh)
│   ├── claims.go          # User claims struct
│   └── session.go         # Session management
├── router/                # HTTP/gRPC routing
│   ├── api/v1/            # Connect RPC + gRPC-Gateway handlers
│   │   ├── v1.go          # Service registration, gateway setup
│   │   ├── acl_config.go  # Public endpoints whitelist
│   │   ├── connect_interceptors.go  # Auth, logging, recovery interceptors
│   │   ├── connect_services.go      # Connect RPC handlers (optional wrapper)
│   │   ├── memo_service.go          # MemoService implementation
│   │   ├── user_service.go          # UserService implementation
│   │   └── ...                      # Other service implementations
│   ├── fileserver/        # Static file serving for uploads
│   ├── frontend/          # SPA serving
│   └── rss/               # RSS feed generation
└── runner/                # Background tasks
    ├── s3presign/         # S3 presigned URL management
    └── memopayload/       # Memo content processing (tags, links, tasks)
```

### Key Server Files

**`server/server.go`**:
```go
func NewServer(ctx context.Context, profile *profile.Profile) (*Server, error) {
    s := &Server{Profile: profile}
    // 1. Initialize Echo
    s.echo = echo.New()
    s.echo.HideBanner = true
    s.echo.Use(middleware.Recover(), middleware.Logger())
    // 2. Initialize store
    s.Store, _ = store.New(ctx, profile)
    // 3. Initialize services
    s.initV1Router()
    // 4. Start background runners
    s.startRunner(ctx)
    return s, nil
}
```

**`server/router/api/v1/v1.go`**:
```go
func (v1 *APIv1) initV1Router(ctx context.Context, s *server.Server) {
    // Register Connect RPC
    memosrv := NewMemoService(v1.Store, v1.Profile)
    v1Pb.RegisterMemoServiceServer(s.GRPCServer, memosrv)

    // Register gRPC-Gateway
    gmux := runtime.NewServeMux()
    v1Pb.RegisterMemoServiceHandlerServer(ctx, gmux, memosrv)
    s.Echo.GET("/api/v1/memos", echo.WrapHandler(gmux))
}
```

**`server/router/api/v1/connect_interceptors.go`**:
```go
func (s *ConnectInterceptor) Interceptor() connect.UnaryInterceptorFunc {
    return func(next connect.UnaryFunc) connect.UnaryFunc {
        return func(ctx context.Context, req connect.AnyRequest) (connect.AnyResponse, error) {
            // 1. Metadata → Logging → Recovery → Auth order
            ctx = withLogger(ctx, s.Logger)
            if err := s.AuthInterceptor(ctx, req); err != nil {
                return nil, err
            }
            return next(ctx, req)
        }
    }
}
```

**`server/router/api/v1/acl_config.go`**:
```go
var PublicMethods = map[string]struct{}{
    "AuthService/SignIn":           {},
    "AuthService/RefreshToken":     {},
    "InstanceService/GetInstanceProfile": {},
    "InstanceService/GetInstanceSetting": {},
    "UserService/CreateUser":       {},
    "UserService/GetUser":          {},
    "IdentityProviderService/ListIdentityProviders": {},
    "MemoService/GetMemo":          {},
    "MemoService/ListMemos":        {},
}
```

## Code Conventions

### Error Handling
- Use `errors.Wrap(err, "context")` from `github.com/pkg/errors`
- Use `status.Errorf(codes.NotFound, "message")` for gRPC errors
- Forbidden: `fmt.Errorf`, `ioutil.ReadDir`

### Imports
```go
import (
    // stdlib
    "context"
    "fmt"
    "net/http"
    "time"

    // third-party
    "github.com/labstack/echo/v4"
    "github.com/pkg/errors"
    "connectrpc.com/connect"

    // local - use your project path
    "github.com/usememos/memos/internal/profile"
    "github.com/usememos/memos/server"
    "github.com/usememos/memos/store"
)
```
- Group: stdlib, third-party, local
- Sort alphabetically within groups
- Use `goimports -w .`

### Project Structure
```
cmd/              # Entry point (main.go with Cobra CLI)
server/           # HTTP/gRPC server
  auth/           # Authentication logic
  router/         # API routing
    api/v1/       # Connect + gRPC-Gateway handlers
    fileserver/   # Static file serving
    frontend/     # SPA serving
    rss/          # RSS feeds
  runner/         # Background tasks
store/            # Data layer
  db/{driver}/    # Database implementations
  cache/          # In-memory cache
  migration/      # Schema migrations
  seed/           # Demo data
  test/           # Test utilities
proto/            # Protocol buffers
  api/v1/         # Service definitions
  gen/            # Generated code (auto)
  buf.gen.yaml    # Required: code gen config
  buf.yaml        # Required: lint config
plugin/           # Extensible features
internal/         # Internal utilities
```

### Linting
- Tool: `golangci-lint` (`.golangci.yaml`)
- Formatter: `goimports`
- Linters: revive, govet, staticcheck, misspell, gocritic, godot

## Common Commands

```bash
# Dev server
go run ./cmd/memos --mode dev --port 8081

# Tests
go test ./...
go test -run TestName ./path/...
go test -cover ./...

# Lint & Format
golangci-lint run
goimports -w .

# Proto
cd proto && buf generate && buf lint
```

## Workflows

### Add API Endpoint
1. Create `proto/api/v1/{service}_service.proto`
   - Define request/response messages
   - Add RPC method with `google.api.http` annotation
2. Run `cd proto && buf generate`
3. Create `server/router/api/v1/{service}_service.go`
   - Implement service struct with store dependency
   - Implement Connect RPC handler methods
4. Register in `server/router/api/v1/v1.go`
5. Add to `acl_config.go` if public endpoint
6. Add frontend hook in `web/src/hooks/`

### Add Database Model
1. Create `store/migration/{driver}/{version}/NN__description.sql`
2. Update `store/migration/{driver}/LATEST.sql`
3. Update `store/driver.go` interface
4. Implement in `store/db/{driver}/*.go`
5. Add to `store/store.go` if caching needed

## Key Files
- `cmd/memos/main.go` - Entry point, CLI setup
- `server/server.go` - Server initialization
- `server/auth/authenticator.go` - Token validation
- `server/router/api/v1/v1.go` - Service registration
- `server/router/api/v1/connect_interceptors.go` - Interceptors
- `store/driver.go` - Database interface
- `store/store.go` - Store wrapper with caching
- `store/migrator.go` - Migration logic
- `proto/buf.gen.yaml` - Required: code generation config
- `proto/buf.yaml` - Required: lint config
