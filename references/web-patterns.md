# GoFrame Web Development Patterns

This guide covers the standard patterns for building Web applications with GoFrame, focusing on the API definition and the Controller → Service → Logic layering.

## Core Architecture

GoFrame follows a strict layered architecture:
1. **API Layer (`api/`)**: Defines the external interface (Request/Response) using `g.Meta` tags
2. **Controller Layer (`internal/controller/`)**: Handles HTTP requests, calls the Service layer
3. **Service Layer (`internal/service/`)**: Interfaces for business logic (auto-generated)
4. **Logic Layer (`internal/logic/`)**: Actual implementation of business logic

## 1. API Definition

Define your request and response structures in `api/module/v1/`.

### ✅ Correct Pattern
```go
package v1

import "github.com/gogf/gf/v2/frame/g"

type UserGetReq struct {
    g.Meta `path:"/user/:id" tags:"User" method:"get" summary:"Get user by ID"`
    Id     uint `json:"id" v:"required|min:1#ID is required|ID must be positive" dc:"User ID"`
}

type UserGetRes struct {
    Id       uint   `json:"id" dc:"User ID"`
    Name     string `json:"name" dc:"User name"`
    Email    string `json:"email" dc:"User email"`
}

type UserCreateReq struct {
    g.Meta   `path:"/user" tags:"User" method:"post" summary:"Create new user"`
    Name     string `json:"name" v:"required|length:2,50#Name is required|Name length must be 2-50" dc:"User name"`
    Email    string `json:"email" v:"required|email#Email is required|Invalid email format" dc:"User email"`
    Password string `json:"password" v:"required|password#Password is required|Password too weak" dc:"User password"`
}

type UserCreateRes struct {
    Id uint `json:"id" dc:"Created user ID"`
}
```

### Key Tags
| Tag | Purpose | Example |
|-----|---------|---------|
| `g.Meta` | Routing and documentation | `path:"/user" method:"post"` |
| `path` | URL path with parameters | `path:"/user/:id"` |
| `method` | HTTP method | `method:"get"` or `method:"post"` |
| `tags` | OpenAPI tag grouping | `tags:"User"` |
| `summary` or `sm` | API summary (OpenAPI) | `sm:"获取用户信息"` |
| `v` | Validation rules | `v:"required\|email"` |
| `dc` | Description (OpenAPI) | `dc:"User email"` |
| `json` | JSON field name | `json:"user_id"` |

### ❌ Incorrect Pattern
```go
// Missing g.Meta - routing won't work
type BadReq struct {
    Id int
}

// Missing validation - security risk
type UnsafeReq struct {
    g.Meta `path:"/unsafe" method:"post"`
    Input  string // No validation!
}
```

## 2. Controller Implementation

Controllers should be thin - only handle request/response orchestration.

### ✅ Correct Pattern
```go
package user

import (
    "context"
    "project/api/user/v1"
    "project/internal/service"
)

type ControllerV1 struct{}

func NewV1() *ControllerV1 {
    return &ControllerV1{}
}

func (c *ControllerV1) Get(ctx context.Context, req *v1.UserGetReq) (res *v1.UserGetRes, err error) {
    user, err := service.User().GetById(ctx, req.Id)
    if err != nil {
        return nil, err
    }
    return &v1.UserGetRes{
        Id:    user.Id,
        Name:  user.Name,
        Email: user.Email,
    }, nil
}

func (c *ControllerV1) Create(ctx context.Context, req *v1.UserCreateReq) (res *v1.UserCreateRes, err error) {
    id, err := service.User().Create(ctx, req.Name, req.Email, req.Password)
    if err != nil {
        return nil, err
    }
    return &v1.UserCreateRes{Id: id}, nil
}
```

### ❌ Incorrect Pattern
```go
// Business logic in controller - WRONG!
func (c *ControllerV1) Create(ctx context.Context, req *v1.UserCreateReq) (res *v1.UserCreateRes, err error) {
    // Don't do database operations here!
    _, err = dao.User.Ctx(ctx).Data(do.User{...}).Insert()
    // ...
}
```

## 3. Logic & Service Separation

### Logic Implementation (`internal/logic/user/user.go`)
```go
package user

import (
    "context"

    "project/internal/dao"
    "project/internal/model/do"
    "project/internal/model/entity"
    "project/internal/service"
)

type sUser struct{}

func init() {
    service.RegisterUser(New())
}

func New() *sUser {
    return &sUser{}
}

func (s *sUser) GetById(ctx context.Context, id uint) (*entity.User, error) {
    var user *entity.User
    err := dao.User.Ctx(ctx).Where(dao.User.Columns().Id, id).Scan(&user)
    return user, err
}

func (s *sUser) Create(ctx context.Context, name, email, password string) (uint, error) {
    result, err := dao.User.Ctx(ctx).Data(do.User{
        Name:     name,
        Email:    email,
        Password: password, // In real app, hash this!
    }).Insert()
    if err != nil {
        return 0, err
    }
    id, _ := result.LastInsertId()
    return uint(id), nil
}
```

### Generate Service Interface
After writing logic, run:
```bash
gf gen service
```

This generates `internal/service/user.go` with the interface.

## 4. Router Registration

Register controllers in `internal/cmd/cmd.go`:

```go
package cmd

import (
    "context"

    "github.com/gogf/gf/v2/frame/g"
    "github.com/gogf/gf/v2/net/ghttp"
    "github.com/gogf/gf/v2/os/gcmd"

    "project/internal/controller/user"
)

var Main = gcmd.Command{
    Name:  "main",
    Usage: "main",
    Brief: "start http server",
    Func: func(ctx context.Context, parser *gcmd.Parser) (err error) {
        s := g.Server()
        s.Group("/", func(group *ghttp.RouterGroup) {
            group.Middleware(ghttp.MiddlewareHandlerResponse)
            group.Bind(
                user.NewV1(),
            )
        })
        s.Run()
        return nil
    },
}
```

## 5. Middleware

### Standard Response Middleware
```go
group.Middleware(ghttp.MiddlewareHandlerResponse)
```

This wraps responses in a standard JSON format:
```json
{
    "code": 0,
    "message": "success",
    "data": { ... }
}
```

### Custom Middleware
```go
func AuthMiddleware(r *ghttp.Request) {
    token := r.GetHeader("Authorization")
    if token == "" {
        r.Response.WriteStatus(http.StatusForbidden)
        r.Exit()
        return
    }
    // Validate token...
    r.Middleware.Next()
}

// Usage
group.Middleware(AuthMiddleware)
```

### JWT Authentication Middleware (from StarBook Tutorial)
```go
package middleware

import (
    "net/http"
    "project/internal/consts"
    
    "github.com/gogf/gf/v2/net/ghttp"
    "github.com/golang-jwt/jwt/v5"
)

func Auth(r *ghttp.Request) {
    tokenString := r.Header.Get("Authorization")
    token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
        return []byte(consts.JwtKey), nil
    })
    if err != nil || !token.Valid {
        r.Response.WriteStatus(http.StatusForbidden)
        r.Exit()
    }
    r.Middleware.Next()
}
```

> **Note**: `r.Middleware.Next()` at the end = pre-middleware (before handler).
> `r.Middleware.Next()` at the start = post-middleware (after handler).

## 6. Accessing HTTP Request in Logic Layer

In the Logic layer, you cannot directly access the HTTP request. Use `g.RequestFromCtx(ctx)`:

```go
func (s *sUser) Info(ctx context.Context) (*entity.User, error) {
    // Get HTTP request from context
    tokenString := g.RequestFromCtx(ctx).Request.Header.Get("Authorization")
    
    // Parse JWT to get user ID
    tokenClaims, _ := jwt.ParseWithClaims(tokenString, &jwtClaims{}, func(token *jwt.Token) (interface{}, error) {
        return []byte(consts.JwtKey), nil
    })
    
    if claims, ok := tokenClaims.Claims.(*jwtClaims); ok && tokenClaims.Valid {
        var user *entity.User
        err := dao.Users.Ctx(ctx).Where("id", claims.Id).Scan(&user)
        return user, err
    }
    return nil, gerror.New("invalid token")
}
```

## Key Principles
- **Use `g.Meta`**: Leverage GoFrame's metadata-driven routing
- **Validation**: Always use the `v` tag for request validation
- **Service Layer**: Controllers call Service, never Logic or DAO directly
- **Error Handling**: Use `gerror.Wrap()` to add context to errors
