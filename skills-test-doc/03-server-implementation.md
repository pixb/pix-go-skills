# 测试场景 3：Server 层实现

## 测试目标

验证 AI 是否能正确实现 go-project-server skill 中的规范，包括：
- Port reuse 模式
- Connect 拦截器链
- 双协议注册
- 服务实现模式

## 测试提示

向 AI 发送以下请求：

```
基于 test-api 项目的 proto 定义，实现 UserService 的 Server 端代码：

1. 在 server/server.go 中实现 Port Reuse 模式（Echo + gRPC 共享端口）
2. 实现 server/router/api/v1/connect_interceptors.go，包含：
   - LoggingInterceptor
   - RecoveryInterceptor
   - AuthInterceptor
3. 实现 server/router/api/v1/v1.go 中的服务注册（双协议）
4. 实现 server/router/api/v1/user_service.go
5. 实现 server/auth/authenticator.go 中的 JWT 认证

请按照 go-project-server skill 中的规范编写代码。
```

## 预期结果

### server/server.go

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

### connect_interceptors.go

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

### v1.go

```go
func (r *APIv1Router) Register(ctx context.Context, s *server.Server) {
    userService := NewUserService(r.Store, r.Profile)

    // Register with gRPC server
    v1pb.RegisterUserServiceServer(s.GRPC, userService)
    reflection.Register(s.GRPC)

    // Create gRPC-Gateway mux
    gmux := runtime.NewServeMux()
    opts := []grpc.DialOption{grpc.WithInsecure()}
    v1pb.RegisterUserServiceHandlerFromEndpoint(ctx, gmux, s.Addr, opts)

    // Mount gRPC-Gateway on Echo at /api/v1/*
    apiGroup := s.Echo.Group("/api/v1")
    apiGroup.Any("/*", echo.WrapHandler(gmux))

    // Mount Connect RPC handlers at /memos.api.v1/*
    connectGroup := s.Echo.Group("/memos.api.v1")
    connectGroup.Any("/*", echo.WrapHandler(connect.NewUserServiceHandler(userService)))
}
```

### user_service.go

```go
type UserService struct {
    Store   *store.Store
    Profile *profile.Profile
}

func (s *UserService) GetUser(ctx context.Context, req *connect.Request[v1pb.GetUserRequest]) (*connect.Response[v1pb.User], error) {
    claims, err := auth.GetUserClaims(ctx)
    if err != nil {
        return nil, connect.NewError(connect.CodeUnauthenticated, err)
    }

    user, err := s.Store.GetUser(ctx, &store.FindUser{
        ID: parseUserID(req.Msg.Name),
    })
    if err != nil {
        return nil, connect.NewError(connect.CodeInternal, errors.Wrap(err, "get user"))
    }

    return connect.NewResponse(convertToProto(user)), nil
}
```

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| Port reuse 模式 | ✓ |  |  |
| LoggingInterceptor | ✓ |  |  |
| RecoveryInterceptor | ✓ |  |  |
| AuthInterceptor | ✓ |  |  |
| gRPC 服务注册 | ✓ |  |  |
| gRPC-Gateway 注册 | ✓ |  |  |
| Connect handler 注册 | ✓ |  |  |
| 错误处理使用 errors.Wrap | ✓ |  |  |
| Connect.NewError 使用 | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 3，以下是结果：

[粘贴上述记录结果]

请根据这些结果更新 go-project-server skill。
```
