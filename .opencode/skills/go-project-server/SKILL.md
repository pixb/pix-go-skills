---
name: go-project-server
description: Server implementation including Echo HTTP, Connect RPC interceptors, dual protocol registration, and port reuse
---

# Server Implementation

## Directory Structure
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
│   │   ├── connect_interceptors.go  # Interceptors chain
│   │   ├── connect_services.go      # Connect RPC handlers
│   │   ├── memo_service.go          # MemoService implementation
│   │   ├── user_service.go          # UserService implementation
│   │   └── ...
│   ├── fileserver/        # Static file serving for uploads
│   ├── frontend/          # SPA serving
│   └── rss/               # RSS feed generation
└── runner/                # Background tasks
    ├── s3presign/         # S3 presigned URL management
    └── memopayload/       # Memo content processing
```

## Port Reuse - Single Port for HTTP and gRPC

```go
func (s *Server) Start(ctx context.Context) error {
    addr := fmt.Sprintf("%s:%d", s.Profile.Addr, s.Profile.Port)
    listener, err := net.Listen("tcp", addr)
    if err != nil {
        return fmt.Errorf("failed to listen: %w", err)
    }

    // Start gRPC server on the same port
    go func() {
        if err := s.GRPC.Serve(listener); err != nil {
            // Handle error
        }
    }()

    // Start Echo HTTP server
    s.Echo.GET("/healthz", func(c echo.Context) error {
        return c.String(http.StatusOK, "OK")
    })
    return s.Echo.Start(addr)
}
```

## Connect Interceptors Chain

```go
func LoggingInterceptor(next connect.UnaryFunc) connect.UnaryFunc {
    return func(ctx context.Context, req connect.AnyRequest) (connect.AnyResponse, error) {
        logger := slog.With("method", req.Spec().Procedure)
        logger.Info("received request")
        return next(ctx, req)
    }
}

func RecoveryInterceptor(next connect.UnaryFunc) connect.UnaryFunc {
    return func(ctx context.Context, req connect.AnyRequest) (connect.AnyResponse, error) {
        defer func() {
            if r := recover(); r != nil {
                connect.NewError(connect.CodeInternal, fmt.Errorf("panic: %v", r))
            }
        }()
        return next(ctx, req)
    }
}

func AuthInterceptor(store *store.Store) connect.UnaryFunc {
    return func(ctx context.Context, req connect.AnyRequest) (connect.AnyResponse, error) {
        token := req.Header().Get("Authorization")
        if token == "" {
            return nil, connect.NewError(connect.CodeUnauthenticated, errors.New("missing token"))
        }
        claims, err := auth.Authenticate(token, store)
        if err != nil {
            return nil, connect.NewError(connect.CodeUnauthenticated, err)
        }
        ctx = auth.SetUserClaimsInContext(ctx, claims)
        return next(ctx, req)
    }
}
```

## Service Registration (Dual Protocol)

```go
func (r *APIv1Router) Register(ctx context.Context, s *server.Server) {
    memoService := NewMemoService(r.Store, r.Profile)

    // 1. Register with gRPC server (for gRPC-Gateway)
    v1pb.RegisterMemoServiceServer(s.GRPC, memoService)
    reflection.Register(s.GRPC)

    // 2. Create gRPC-Gateway mux
    gmux := runtime.NewServeMux()
    opts := []grpc.DialOption{grpc.WithInsecure()}
    v1pb.RegisterMemoServiceHandlerFromEndpoint(ctx, gmux, s.Addr, opts)

    // 3. Mount gRPC-Gateway on Echo at /api/v1/*
    apiGroup := s.Echo.Group("/api/v1")
    apiGroup.Any("/*", echo.WrapHandler(gmux))

    // 4. Mount Connect RPC handlers at /memos.api.v1/*
    connectGroup := s.Echo.Group("/memos.api.v1")
    connectGroup.Any("/*", echo.WrapHandler(connect.NewMemoServiceHandler(memoService)))
}
```

## Public Endpoints ACL

```go
var PublicMethods = map[string]struct{}{
    "AuthService/SignIn":        {},
    "AuthService/RefreshToken":  {},
    "InstanceService/GetInstanceProfile":   {},
    "InstanceService/GetInstanceSetting":   {},
    "UserService/CreateUser":     {},
    "UserService/GetUser":        {},
    "MemoService/GetMemo":        {},
    "MemoService/ListMemos":      {},
}
```

## Service Implementation Pattern

```go
type MemoService struct {
    Store   *store.Store
    Profile *profile.Profile
}

func (s *MemoService) ListMemos(ctx context.Context, req *connect.Request[v1pb.ListMemosRequest]) (*connect.Response[v1pb.ListMemosResponse], error) {
    claims, err := auth.GetUserClaims(ctx)
    if err != nil {
        return nil, connect.NewError(connect.CodeUnauthenticated, err)
    }

    memos, err := s.Store.ListMemos(ctx, &store.FindMemo{
        CreatorID: int32(claims.UserID),
    })
    if err != nil {
        return nil, connect.NewError(connect.CodeInternal, errors.Wrap(err, "list memos"))
    }

    return connect.NewResponse(&v1pb.ListMemosResponse{
        Memos: convertToProto(memos),
    }), nil
}
```
