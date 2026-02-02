# GoFrame Troubleshooting Guide

Common issues encountered in GoFrame development and their solutions.

## 1. CLI Errors

### "gf command not found"
**Cause**: `gf-cli` is not installed or not in your PATH.
**Solution**: 
- Install: `go install github.com/gogf/gf/cli/v2/gf@latest`
- Add `$GOPATH/bin` to your system PATH.

### "gf gen dao" generates nothing
**Cause**: Incorrect `hack/config.yaml` or missing database connection.
**Solution**:
- Check `hack/config.yaml` for correct `link` and `tables`.
- Ensure the database is reachable from your environment.

## 2. Dependency Issues

### Circular Dependencies
**Cause**: `internal/logic` or `internal/service` packages importing each other in a loop.
**Solution**:
- Business logic MUST reside in `logic`, not `service`.
- Controllers should only import `service` (interfaces), never `logic` (implementations).
- Use `gf gen service` to ensure service interfaces are clean.

## 3. ORM Mapping Issues

### Fields are empty after `Scan`
**Cause**: Struct field names don't match database column names (case-insensitive) or missing ORM tags.
**Solution**:
- Use `gf gen dao` to ensure entities match the database.
- Use `dao.Table.Columns().Field` to ensure correct field names in queries.
- Check for `orm:"column_name"` tags if using custom structs.

## 4. Web Server Issues

### "404 Not Found" but route exists
**Cause**: Router registration order or missing middleware integration.
**Solution**:
- Check `internal/cmd/cmd.go` for correct `Bind` calls.
- Run with `g.Server().SetDumpRouterMap(true)` to see the actual registered routes.

## 5. Microservice Issues

### "Connection Refused" in gRPC
**Cause**: Service discovery not configured or server not started.
**Solution**:
- Verify `discovery` configuration in `manifest/config/config.yaml`.
- Ensure the server is running on the expected port.
