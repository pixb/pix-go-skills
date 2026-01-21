---
name: go-project-main
description: Patterns for main entry point, CLI configuration with Cobra/Viper, profile initialization, server startup with cmux, and graceful shutdown
---

# Main Entry Point Patterns

## CLI Structure with Cobra

```go
var (
    rootCmd = &cobra.Command{
        Use:   "appname",
        Short: "Short description",
        Run: func(_ *cobra.Command, _ []string) {
            // Application logic
        },
    }
)

func main() {
    if err := rootCmd.Execute(); err != nil {
        panic(err)
    }
}
```

## Configuration with Viper

```go
func init() {
    viper.SetDefault("mode", "dev")
    viper.SetDefault("driver", "sqlite")
    viper.SetDefault("port", 8081)

    rootCmd.PersistentFlags().String("mode", "dev", "mode description")
    rootCmd.PersistentFlags().String("addr", "", "address")
    rootCmd.PersistentFlags().Int("port", 8081, "port")
    rootCmd.PersistentFlags().String("data", "", "data directory")
    rootCmd.PersistentFlags().String("driver", "sqlite", "database driver")
    rootCmd.PersistentFlags().String("dsn", "", "database source name")
    rootCmd.PersistentFlags().String("instance-url", "", "instance URL")

    viper.BindPFlag("mode", rootCmd.PersistentFlags().Lookup("mode"))
    viper.BindPFlag("addr", rootCmd.PersistentFlags().Lookup("addr"))
    // ... bind other flags

    viper.SetEnvPrefix("app")
    viper.AutomaticEnv()
}
```

## Profile Validation Pattern

```go
type Profile struct {
    Mode     string
    Addr     string
    Port     int
    UNIXSock string
    Data     string
    DSN      string
    Driver   string
    Version  string
    InstanceURL string
}

func (p *Profile) Validate() error {
    // Default mode validation
    if p.Mode != "demo" && p.Mode != "dev" && p.Mode != "prod" {
        p.Mode = "demo"
    }

    // Auto-create data directory in prod mode
    if p.Mode == "prod" && p.Data == "" {
        if runtime.GOOS == "windows" {
            p.Data = filepath.Join(os.Getenv("ProgramData"), "appname")
        } else {
            p.Data = "/var/opt/appname"
        }
    }

    // Verify data directory exists
    dataDir, err := checkDataDir(p.Data)
    if err != nil {
        return err
    }
    p.Data = dataDir

    // Auto-generate DSN for sqlite
    if p.Driver == "sqlite" && p.DSN == "" {
        p.DSN = filepath.Join(dataDir, fmt.Sprintf("appname_%s.db", p.Mode))
    }

    return nil
}

func checkDataDir(dataDir string) (string, error) {
    if !filepath.IsAbs(dataDir) {
        relativeDir := filepath.Join(filepath.Dir(os.Args[0]), dataDir)
        absDir, _ := filepath.Abs(relativeDir)
        dataDir = absDir
    }
    dataDir = strings.TrimRight(dataDir, "\\/")
    if _, err := os.Stat(dataDir); err != nil {
        return "", fmt.Errorf("unable to access data folder %s: %w", dataDir, err)
    }
    return dataDir, nil
}
```

## Application Startup Flow

```go
func main() {
    instanceProfile := &profile.Profile{
        Mode:        viper.GetString("mode"),
        Addr:        viper.GetString("addr"),
        Port:        viper.GetInt("port"),
        UNIXSock:    viper.GetString("unix-sock"),
        Data:        viper.GetString("data"),
        Driver:      viper.GetString("driver"),
        DSN:         viper.GetString("dsn"),
        InstanceURL: viper.GetString("instance-url"),
        Version:     version.GetCurrentVersion(viper.GetString("mode")),
    }
    if err := instanceProfile.Validate(); err != nil {
        panic(err)
    }

    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    // Initialize database driver
    dbDriver, err := db.NewDBDriver(instanceProfile)
    if err != nil {
        panic(err)
    }

    // Create store instance and run migrations
    storeInstance := store.New(dbDriver, instanceProfile)
    if err := storeInstance.Migrate(ctx); err != nil {
        panic(err)
    }

    // Create server
    s, err := server.NewServer(ctx, instanceProfile, storeInstance)
    if err != nil {
        panic(err)
    }

    // Start server
    if err := s.Start(ctx); err != nil {
        panic(err)
    }

    printGreetings(instanceProfile)

    // Wait for shutdown signal
    <-ctx.Done()
}
```

## Signal Handling and Graceful Shutdown

```go
c := make(chan os.Signal, 1)
signal.Notify(c, os.Interrupt, syscall.SIGTERM)

go func() {
    <-c
    s.Shutdown(ctx)
    cancel()
}()

// Wait for context cancellation (triggered by signal)
<-ctx.Done()
```

## Server Structure with cmux

```go
type Server struct {
    Secret  string
    Profile *profile.Profile
    Store   *store.Store

    echoServer        *echo.Echo
    grpcServer        *grpc.Server
    apiV1Service      *v1.APIV1Service
    runnerCancelFuncs []context.CancelFunc
}

func NewServer(ctx context.Context, profile *profile.Profile, store *store.Store) (*Server, error) {
    s := &Server{
        Store:   store,
        Profile: profile,
    }

    echoServer := echo.New()
    echoServer.Debug = true
    echoServer.HideBanner = true
    echoServer.Use(middleware.Recover())
    s.echoServer = echoServer

    s.apiV1Service = v1.NewAPIV1Service(secret, profile, store)

    return s, nil
}

func (s *Server) Start(ctx context.Context) error {
    // Determine address and network type
    // If UNIXSock is empty, use TCP on Addr:Port
    // Otherwise, use Unix socket (overrides TCP settings)
    var address, network string
    if len(s.Profile.UNIXSock) == 0 {
        address = fmt.Sprintf("%s:%d", s.Profile.Addr, s.Profile.Port)
        network = "tcp"
    } else {
        address = s.Profile.UNIXSock
        network = "unix"
    }

    // Create single listener on the address
    listener, err := net.Listen(network, address)
    if err != nil {
        return fmt.Errorf("failed to listen: %w", err)
    }

    // Create cmux to multiplex different protocols on single port
    m := cmux.New(listener)

    // Match HTTP/1.1 traffic (for REST API and gRPC-Web)
    // HTTP/1Fast is faster than HTTP1, good for short-lived connections
    httpListener := m.Match(cmux.HTTP1Fast())

    // Match HTTP/2 traffic (for standard gRPC)
    // Must match before HTTP/1 to avoid conflicts
    grpcListener := m.Match(cmux.HTTP2())

    // Create gRPC server and register services
    s.grpcServer = grpc.NewServer()
    v1pb.RegisterUserServiceServer(s.grpcServer, s.apiV1Service)
    v1pb.RegisterMemoServiceServer(s.grpcServer, s.apiV1Service)
    // ... register other services

    // Start gRPC server on HTTP/2 listener
    go s.grpcServer.Serve(grpcListener)

    // Configure Echo to use HTTP/1 listener
    s.echoServer.Listener = httpListener
    go s.echoServer.Start(address)

    // Start cmux to route incoming connections
    go m.Serve()

    // Start background runners
    s.StartBackgroundRunners(ctx)

    return nil
}
```

## APIV1Service Definition (server/router/api/v1/v1.go)

```go
package v1

type APIV1Service struct {
    // Embed unimplemented servers to satisfy interface requirements
    v1pb.UnimplementedInstanceServiceServer
    v1pb.UnimplementedAuthServiceServer
    v1pb.UnimplementedUserServiceServer
    v1pb.UnimplementedMemoServiceServer
    v1pb.UnimplementedAttachmentServiceServer
    v1pb.UnimplementedShortcutServiceServer
    v1pb.UnimplementedActivityServiceServer
    v1pb.UnimplementedIdentityProviderServiceServer

    Secret          string
    Profile         *profile.Profile
    Store           *store.Store
    MarkdownService markdown.Service
}

func NewAPIV1Service(secret string, profile *profile.Profile, store *store.Store) *APIV1Service {
    return &APIV1Service{
        Secret:          secret,
        Profile:         profile,
        Store:           store,
        MarkdownService: markdown.NewService(),
    }
}
```

## Connect Handler Registration (server/router/api/v1/v1.go)

```go
func (s *APIV1Service) RegisterGateway(ctx context.Context, echoServer *echo.Echo) error {
    // gRPC-Gateway mux with auth middleware
    gwMux := runtime.NewServeMux()
    v1pb.RegisterUserServiceHandlerServer(ctx, gwMux, s)
    v1pb.RegisterMemoServiceHandlerServer(ctx, gwMux, s)
    // ... register other services

    gwGroup := echoServer.Group("")
    gwGroup.Use(middleware.CORS())
    handler := echo.WrapHandler(gwMux)
    gwGroup.Any("/api/v1/*", handler)

    // Connect handlers for browser clients
    connectMux := http.NewServeMux()
    connectHandler := NewConnectServiceHandler(s)
    connectHandler.RegisterConnectHandlers(connectMux,
        connect.WithInterceptors(
            NewMetadataInterceptor(),
            NewLoggingInterceptor(s.Profile.IsDev()),
            NewRecoveryInterceptor(s.Profile.IsDev()),
            NewAuthInterceptor(s.Store, s.Secret),
        ),
    )

    connectGroup := echoServer.Group("")
    connectGroup.Any("/memos.api.v1.*", echo.WrapHandler(connectMux))

    return nil
}
```

## ConnectServiceHandler Wrapper (server/router/api/v1/connect_handler.go)

```go
type ConnectServiceHandler struct {
    *APIV1Service
}

func NewConnectServiceHandler(svc *APIV1Service) *ConnectServiceHandler {
    return &ConnectServiceHandler{APIV1Service: svc}
}

func (s *ConnectServiceHandler) RegisterConnectHandlers(mux *http.ServeMux, opts ...connect.HandlerOption) {
    apiv1connect.NewUserServiceHandler(s, opts...)
    apiv1connect.NewMemoServiceHandler(s, opts...)
    // ... register other services
}
```

## Background Runners Pattern

```go
func (s *Server) StartBackgroundRunners(ctx context.Context) {
    bgContext, bgCancel := context.WithCancel(ctx)
    s.runnerCancelFuncs = append(s.runnerCancelFuncs, bgCancel)

    // Example: S3 presign runner
    runner := s3presign.NewRunner(s.Store)
    runner.RunOnce(ctx)

    go func() {
        runner.Run(bgContext)
        slog.Info("runner stopped")
    }()
}

func (s *Server) Shutdown(ctx context.Context) {
    ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
    defer cancel()

    // Cancel background runners
    for _, cancelFunc := range s.runnerCancelFuncs {
        if cancelFunc != nil {
            cancelFunc()
        }
    }

    // Graceful gRPC shutdown
    if s.grpcServer != nil {
        s.grpcServer.GracefulStop()
    }

    // Shutdown echo server
    if err := s.echoServer.Shutdown(ctx); err != nil {
        slog.Error("failed to shutdown server", "error", err)
    }

    // Close database
    if err := s.Store.Close(); err != nil {
        slog.Error("failed to close database", "error", err)
    }
}
```

## cmux Multiplexing Flow

```
                    ┌─────────────────────────┐
                    │   Single Listener       │
                    │   (TCP or Unix Socket)  │
                    └───────────┬─────────────┘
                                │
                    ┌───────────▼─────────────┐
                    │       cmux.New()        │
                    │   Connection Multiplexer│
                    └───────────┬─────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
    ┌─────────▼─────────┐ ┌─────▼─────┐ ┌───────▼───────┐
    │  cmux.HTTP1Fast() │ │   Other   │ │  cmux.HTTP2() │
    │  (HTTP/1.1)       │ │ (matcher) │ │  (HTTP/2)     │
    └─────────┬─────────┘ └─────┬─────┘ └───────┬───────┘
              │                 │               │
    ┌─────────▼─────────┐ ┌─────▼─────┐ ┌───────▼───────┐
    │   Echo Server     │ │  ...      │ │  gRPC Server  │
    │   (REST + Gateway)│ │           │ │  (RPC calls)  │
    └───────────────────┘ └───────────┘ └───────────────┘
```

## Key Patterns Summary

| Pattern | Location | Purpose |
|---------|----------|---------|
| Cobra + Viper | `cmd/main.go` | CLI flags and env vars |
| Profile validation | `internal/profile/profile.go` | Config setup and defaults |
| cmux multiplexing | `server/server.go` | HTTP/1.1 + HTTP/2 on single port |
| `len(UNIXSock) == 0` | `server/server.go:215` | TCP vs Unix socket selection |
| Signal handling | `cmd/main.go` | SIGINT/SIGTERM graceful shutdown |
| Background runners | `server/server.go` | Long-running tasks with cancellation |

## Development vs Production Mode

```go
func (p *Profile) IsDev() bool {
    return p.Mode != "prod"
}

func printGreetings(profile *profile.Profile) {
    fmt.Printf("App %s started successfully!\n", profile.Version)

    if profile.IsDev() {
        fmt.Fprint(os.Stderr, "Development mode is enabled\n")
        if profile.DSN != "" {
            fmt.Fprintf(os.Stderr, "Database: %s\n", profile.DSN)
        }
    }

    fmt.Printf("Data directory: %s\n", profile.Data)
    fmt.Printf("Server running on port %d\n", profile.Port)
}
```
