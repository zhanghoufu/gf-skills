# GoFrame Best Practices

Following these best practices ensures your GoFrame applications are robust, maintainable, and performant.

## 1. Error Handling with `gerror`

Always use GoFrame's' `gerror` for creating and wrapping errors. It provides stack traces and error codes.

### ✅ Correct Pattern
```go
if err != nil {
    return gerror.Wrap(err, "failed to process user data")
}

// Creating a new error with a code
return gerror.NewCode(gcode.CodeInvalidParameter, "invalid user id")
```

## 2. Configuration Management

Use `g.Cfg()` to access configuration. Avoid hard-coding environments.

### ✅ Correct Pattern
```go
// Accessing a nested value with a default
port := g.Cfg().MustGet(ctx, "server.address", ":8000").String()
```

## 3. Logging

Use `g.Log()` for structured logging. It integrates with tracing automatically.

### ✅ Correct Pattern
```go
g.Log().Infof(ctx, "user %d logged in from %s", userId, ip)
g.Log().Error(ctx, err)
```

## 4. Context Usage

Always propagate the `context.Context`. It's essential for:
- Tracing (OpenTelemetry)
- Database Transactions
- Request Cancellation
- Logging metadata

## 5. Struct Validation

Leverage the `gvalid` integration in structs.

### ✅ Correct Pattern
```go
type SignUpReq struct {
    Username string `v:"required|length:6,16#Username is required|Username length must be 6-16"`
    Password string `v:"required|password#Password is required"`
}
```

## 6. Resource Management

Use `gres` to pack configuration, SQL, and templates into the binary for easy deployment.
Run `gf pack manifest resource/packed/data.go -n packed` to pack.
