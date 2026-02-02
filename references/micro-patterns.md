# GoFrame Microservice Patterns

This guide covers building gRPC services using GoFrame's' `grpcx` component.

## Architecture Models

### Monorepo (Single Repository)
All microservices in one repository. Better for unified dependency management.

```bash
# Initialize Monorepo project
gf init myproject -m

# Structure
myproject/
├── app/
│   ├── user/        # User service
│   │   ├── main.go
│   │   └── internal/
│   └── word/        # Word service
│       ├── main.go
│       └── internal/
├── hack/
├── utility/
└── go.mod           # Shared dependencies
```

### Multirepo (Multiple Repositories)
Each microservice has its own repository. Better for independent deployment.

## Required Dependencies

```bash
# gRPC component
go get -u github.com/gogf/gf/contrib/rpc/grpcx/v2

# Database driver (MySQL example)
go get -u github.com/gogf/gf/contrib/drivers/mysql/v2

# Service discovery (etcd)
go get -u github.com/gogf/gf/contrib/registry/etcd/v2
```

## 1. Protobuf Definition

Store `.proto` files in the `api/` directory (e.g., `api/user/v1/user.proto`).

### ✅ Correct Pattern
```protobuf
syntax = "proto3";    
package user;
option go_package = "project/api/user/v1";

// User service definition
service User {
    // Get user by ID
    rpc GetOne (GetOneReq) returns (GetOneRes);
    // Create new user
    rpc Create (CreateReq) returns (CreateRes);
}

message GetOneReq {
    uint32 id = 1;
}

message GetOneRes {
    uint32 id = 1;
    string name = 2;
    string email = 3;
}

message CreateReq {
    string name = 1;
    string email = 2;
}

message CreateRes {
    uint32 id = 1;
}
```

## 2. Code Generation

```bash
# Generate Go code from proto
gf gen pb
```

This generates:
- `user.pb.go` - Protobuf message types
- `user_grpc.pb.go` - gRPC service interface
- Controller stub in `internal/controller/`

For database entity to protobuf:
```bash
gf gen pbentity
```

## 3. Service Implementation

Implement the gRPC server in `internal/controller/`.

### ✅ Correct Pattern
```go
package user

import (
    "context"
    
    "google.golang.org/grpc"
    
    "project/api/user/v1"
    "project/internal/service"
    
    "github.com/gogf/gf/contrib/rpc/grpcx/v2"
)

type Controller struct {
    v1.UnimplementedUserServer
}

func Register(s *grpcx.GrpcServer) {
    v1.RegisterUserServer(s.Server, &Controller{})
}

func (c *Controller) GetOne(ctx context.Context, req *v1.GetOneReq) (*v1.GetOneRes, error) {
    user, err := service.User().GetById(ctx, uint(req.Id))
    if err != nil {
        return nil, err
    }
    return &v1.GetOneRes{
        Id:    uint32(user.Id),
        Name:  user.Name,
        Email: user.Email,
    }, nil
}

func (c *Controller) Create(ctx context.Context, req *v1.CreateReq) (*v1.CreateRes, error) {
    id, err := service.User().Create(ctx, req.Name, req.Email)
    if err != nil {
        return nil, err
    }
    return &v1.CreateRes{Id: uint32(id)}, nil
}
```

## 4. Server Startup

Register the gRPC service in `internal/cmd/cmd.go`:

```go
package cmd

import (
    "context"

    "github.com/gogf/gf/v2/os/gcmd"
    "github.com/gogf/gf/contrib/rpc/grpcx/v2"

    "project/internal/controller/user"
)

var Main = gcmd.Command{
    Name:  "main",
    Usage: "main",
    Brief: "start grpc server",
    Func: func(ctx context.Context, parser *gcmd.Parser) (err error) {
        s := grpcx.Server.New()
        user.Register(s)
        s.Run()
        return nil
    },
}
```

## 5. Server Configuration

Configure in `manifest/config/config.yaml`:

```yaml
grpc:
  name:             "user-service"
  address:          ":8000"           # Optional, random port if empty
  logPath:          "./log"
  logStdout:        true
  errorLogEnabled:  true
  accessLogEnabled: true
  errorStack:       true
```

## 6. Client Implementation

### Direct Connection
```go
import (
    "github.com/gogf/gf/contrib/rpc/grpcx/v2"
    "project/api/user/v1"
)

func main() {
    conn := grpcx.Client.MustNewGrpcClientConn("localhost:8000")
    defer conn.Close()
    
    client := v1.NewUserClient(conn)
    res, err := client.GetOne(ctx, &v1.GetOneReq{Id: 1})
    if err != nil {
        panic(err)
    }
    fmt.Println(res)
}
```

### With Service Discovery
```go
// Configure etcd in config.yaml
grpc:
  client:
    user-service:
      registry:
        schema: "etcd"
        address: "127.0.0.1:2379"

// Connect by service name
conn := grpcx.Client.MustNewGrpcClientConn("user-service")
client := v1.NewUserClient(conn)
```

## 7. Service Discovery Configuration

### Using etcd
```yaml
grpc:
  name: "user-service"
  
  # Server-side registration
  registry:
    schema: "etcd"
    address: "127.0.0.1:2379"
```

### Using File (Development)
Default file-based discovery for single-machine testing - no configuration needed.

## Key Principles
- **Use `grpcx`**: GoFrame's wrapper provides better integration
- **Service Discovery**: Configure `registry` for automatic discovery
- **Graceful Shutdown**: `s.Run()` handles signals automatically
- **Context Propagation**: Always pass `ctx` through service calls
- **Error Handling**: Return appropriate gRPC status codes

## 8. Load Balancing

GoFrame's `gsel` component provides built-in load balancing strategies:

| Strategy | Description |
|----------|-------------|
| `LeastConnection` | Route to server with fewest connections |
| `Random` | Random server selection |
| `RoundRobin` | Cycle through servers (default) |
| `Weight` | Weighted distribution |

### Configuration Example
```go
import "github.com/gogf/gf/contrib/rpc/grpcx/v2"

// Set load balancing strategy
grpcx.Balancer.SetBuilder(grpcx.Balancer.WithRandom())
```

## 9. Service Discovery Options

GoFrame supports multiple registry backends via `gsvc`:

| Backend | Package |
|---------|---------|
| etcd | `github.com/gogf/gf/contrib/registry/etcd/v2` |
| zookeeper | `github.com/gogf/gf/contrib/registry/zookeeper/v2` |
| polaris | `github.com/gogf/gf/contrib/registry/polaris/v2` |
| File (default) | Built-in, for local testing only |

## 10. Built-in Tracing

GoFrame microservices have **automatic distributed tracing**:
- TraceID propagates across all service calls
- Same TraceID appears in server and client logs
- No additional configuration required

```
# Server log
2023-03-14 20:52:37.059 {9898c809364a4c17da79e47f3e6c3b8f} /protobuf.Greeter/SayHello, 0.003ms

# Client log
2023-03-14 20:52:37.060 [DEBU] {9898c809364a4c17da79e47f3e6c3b8f} Response: Hello World
```

## 11. Configuration Management

Supports external configuration centers:
- Polaris
- Apollo
- Nacos  
- Consul

Use `gcfg` adapter to connect:
```go
import "github.com/gogf/gf/contrib/config/polaris/v2"

adapter, err := polaris.New(ctx, polaris.Config{...})
g.Cfg().SetAdapter(adapter)
```
