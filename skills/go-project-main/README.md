# go-project-main

Patterns for main entry point, CLI configuration with Cobra/Viper, profile initialization, and server startup/shutdown.

## Key Topics

- CLI structure with Cobra
- Configuration with Viper (flags + env vars)
- Profile validation and data directory setup
- Server initialization with cmux for port multiplexing
- Signal handling (SIGINT, SIGTERM)
- Graceful shutdown pattern
- Background runners with cancellation

## See Also

- [go-project-overview](../go-project-overview/) - Project structure overview
- [go-project-proto](../go-project-proto/) - Protocol buffer patterns
- [go-project-server](../go-project-server/) - Server and API layer
- [go-project-store](../go-project-store/) - Database store layer
- [go-project-conventions](../go-project-conventions/) - Code conventions
