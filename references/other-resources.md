# GoFrame Other Resources

This guide covers additional resources and reference materials for GoFrame development.

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Go | 1.18+ | Required for generics support |
| gf CLI | Latest | `go install github.com/gogf/gf/cmd/gf/v2@latest` |
| IDE | GoLand/VSCode | Recommended with Go plugins |
| Database | MySQL/PostgreSQL/SQLite | Based on project needs |

### Quick Setup

```bash
# Install Go (download from https://golang.org/dl/)
# Verify installation
go version

# Install gf CLI tool
go install github.com/gogf/gf/cmd/gf/v2@latest

# Verify gf CLI
gf version

# Create new project
gf init myproject
cd myproject

# Download dependencies
go mod tidy

# Run the project
gf run main.go
```

### IDE Configuration

**GoLand:**
- Enable Go Modules: `Settings > Go > Go Modules`
- Set GOPROXY: `https://goproxy.cn,direct` (for China)

**VSCode:**
- Install Go extension
- Configure settings:
```json
{
    "go.useLanguageServer": true,
    "gopls": {
        "ui.semanticTokens": true
    }
}
```

---

## Upgrading from v1 to v2

### Key Changes

| Area | v1 | v2 |
|------|----|----|
| Import Path | `github.com/gogf/gf` | `github.com/gogf/gf/v2` |
| Context | Optional | Required (first parameter) |
| Error Handling | Basic | Full stack traces |
| OpenTelemetry | Not built-in | Built-in support |

### Migration Steps

1. **Update Import Paths**
```go
// Before (v1)
import "github.com/gogf/gf/g"
import "github.com/gogf/gf/os/glog"

// After (v2)
import "github.com/gogf/gf/v2/frame/g"
import "github.com/gogf/gf/v2/os/glog"
```

2. **Add Context Parameter**
```go
// Before (v1)
g.Log().Info("message")
g.DB().Query("SELECT * FROM user")

// After (v2)
ctx := gctx.New()
g.Log().Info(ctx, "message")
g.DB().Ctx(ctx).Query("SELECT * FROM user")
```

3. **Update Redis Configuration**
```yaml
# Before (v1)
redis:
  default: "127.0.0.1:6379,0"

# After (v2) - supports cluster
redis:
  default:
    address: "127.0.0.1:6379"
    db: 0
```

4. **Update CLI Tool**
```bash
# Install v2 CLI
go install github.com/gogf/gf/cmd/gf/v2@latest

# Key command changes:
# gf gen model  -> gf gen dao (generates dao, do, entity)
# gf gen ctrl   -> gf gen ctrl (improved)
```

### Common Issues

| Issue | Solution |
|-------|----------|
| Import not found | Update to v2 import paths |
| ctx nil panic | Always pass ctx, use `gctx.New()` if needed |
| Redis config error | Use new structured config format |
| gf gen model missing | Use `gf gen dao` instead |

---

## Printf Format Placeholders

### General Placeholders

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%v` | Default format | `g.Log().Infof(ctx, "%v", data)` |
| `%+v` | With field names (struct) | `fmt.Printf("%+v", user)` |
| `%#v` | Go syntax representation | `fmt.Printf("%#v", data)` |
| `%T` | Type of value | `fmt.Printf("%T", data)` // "main.User" |
| `%%` | Literal percent sign | `fmt.Printf("100%%")` // "100%" |

### Boolean

| Placeholder | Description |
|-------------|-------------|
| `%t` | true or false |

### Integer

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%b` | Binary | `%b` → 1100100 |
| `%c` | Unicode character | `%c` → d |
| `%d` | Decimal | `%d` → 100 |
| `%o` | Octal | `%o` → 144 |
| `%O` | Octal with 0o prefix | `%O` → 0o144 |
| `%x` | Hex lowercase | `%x` → 64 |
| `%X` | Hex uppercase | `%X` → 64 |
| `%U` | Unicode format | `%U` → U+0064 |

### Float

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%e` | Scientific notation | 1.234560e+02 |
| `%E` | Scientific (uppercase) | 1.234560E+02 |
| `%f` | Decimal point | 123.456000 |
| `%F` | Same as %f | 123.456000 |
| `%g` | Shortest of %e or %f | 123.456 |
| `%G` | Shortest of %E or %F | 123.456 |

### String & Bytes

| Placeholder | Description |
|-------------|-------------|
| `%s` | String value |
| `%q` | Quoted string |
| `%x` | Hex of each byte |
| `%X` | Uppercase hex |

### Pointer

| Placeholder | Description |
|-------------|-------------|
| `%p` | Pointer address (hex) |

### Width & Precision

```go
// Width
fmt.Printf("%10d", 42)    // "        42" (right-align)
fmt.Printf("%-10d", 42)   // "42        " (left-align)
fmt.Printf("%010d", 42)   // "0000000042" (zero-pad)

// Precision
fmt.Printf("%.2f", 3.14159)   // "3.14"
fmt.Printf("%.5s", "hello world")  // "hello"
fmt.Printf("%10.2f", 3.14)    // "      3.14"
```

---

## System Signals Reference

### Common Signals (Linux/Unix)

| Signal | Number | Description | Default Action |
|--------|--------|-------------|----------------|
| `SIGHUP` | 1 | Hangup | Terminate |
| `SIGINT` | 2 | Interrupt (Ctrl+C) | Terminate |
| `SIGQUIT` | 3 | Quit (Ctrl+\) | Terminate + core dump |
| `SIGKILL` | 9 | Kill (cannot be caught) | Terminate |
| `SIGTERM` | 15 | Termination request | Terminate |
| `SIGUSR1` | 10 | User-defined signal 1 | Terminate |
| `SIGUSR2` | 12 | User-defined signal 2 | Terminate |
| `SIGPIPE` | 13 | Broken pipe | Terminate |
| `SIGALRM` | 14 | Alarm clock | Terminate |
| `SIGCHLD` | 17 | Child process status | Ignore |
| `SIGCONT` | 18 | Continue if stopped | Continue |
| `SIGSTOP` | 19 | Stop (cannot be caught) | Stop |
| `SIGTSTP` | 20 | Stop from terminal (Ctrl+Z) | Stop |

### Windows Signals

| Signal | Description |
|--------|-------------|
| `SIGINT` | Ctrl+C interrupt |
| `SIGTERM` | Termination request |
| `SIGKILL` | Forced kill (not catchable) |

### Graceful Shutdown in GoFrame

```go
import (
    "os"
    "os/signal"
    "syscall"
)

func main() {
    // Start server
    s := g.Server()
    s.Run()

    // GoFrame Server handles graceful shutdown automatically
    // It listens for SIGINT, SIGTERM and performs graceful shutdown

    // For custom signal handling:
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    // Cleanup
    g.Log().Info(ctx, "Shutting down...")
}
```

### Hot Restart (Unix only)

```go
// GoFrame supports hot restart using SIGUSR1
// kill -USR1 <pid>

// Configuration
s := g.Server()
s.SetGraceful(true)  // Enable graceful restart
s.Run()
```

---

## Useful Links

| Resource | URL |
|----------|-----|
| Official Website | https://goframe.org |
| GitHub Repository | https://github.com/gogf/gf |
| API Documentation | https://pkg.go.dev/github.com/gogf/gf/v2 |
| Community Discord | https://discord.gg/xpbZjPf |
| Example Projects | https://github.com/gogf/gf-demo-user |
