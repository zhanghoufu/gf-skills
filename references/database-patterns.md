# GoFrame Database & ORM Patterns

This guide explains how to use the GoFrame ORM (`gdb`) and the DAO layer generation for efficient database operations.

## Layering: DAO → DO → Entity

GoFrame uses three models to separate database concerns:
1. **Entity**: Direct mapping to table columns (generated, read-only)
2. **DO (Domain Object)**: Used for input to database operations (allows nil/omit)
3. **DAO (Data Access Object)**: Provides the API for interacting with the table

## 1. Configuration

### Database Configuration (`manifest/config/config.yaml`)
```yaml
database:
  default:
    link: "mysql:root:password@tcp(127.0.0.1:3306)/mydb"
    debug: true
```

### CLI Configuration (`hack/config.yaml`)
```yaml
gfcli:
  gen:
    dao:
    - link:            "mysql:root:password@tcp(127.0.0.1:3306)/mydb"
      tables:          ""           # Empty = all tables
      removePrefix:    "gf_"        # Remove table prefix
      descriptionTag:  true         # Add dc tags from comments
      noModelComment:  false        # Include field comments
      jsonCase:        "Snake"      # JSON naming: Snake, Camel, etc.
```

## 2. Generating the Layer

```bash
gf gen dao
```

This generates:
- `internal/dao/*.go` - Data Access Objects (singleton)
- `internal/model/do/*.go` - Domain Objects (for mutations)
- `internal/model/entity/*.go` - Entity structs (table mapping)

## 3. Basic CRUD Operations

### ✅ Correct Pattern (Context-Aware)
```go
import (
    "project/internal/dao"
    "project/internal/model/do"
    "project/internal/model/entity"
)

// Query single record
func GetUser(ctx context.Context, id uint) (*entity.User, error) {
    var user *entity.User
    err := dao.User.Ctx(ctx).
        Where(dao.User.Columns().Id, id).
        Scan(&user)
    return user, err
}

// Query list with conditions
func ListUsers(ctx context.Context, status int, limit int) ([]*entity.User, error) {
    var users []*entity.User
    err := dao.User.Ctx(ctx).
        Where(dao.User.Columns().Status, status).
        Limit(limit).
        Scan(&users)
    return users, err
}

// Insert using DO (Domain Object)
func CreateUser(ctx context.Context, name, email string) (uint, error) {
    result, err := dao.User.Ctx(ctx).Data(do.User{
        Name:      name,
        Email:     email,
        Status:    1,
        CreatedAt: gtime.Now(),
    }).Insert()
    if err != nil {
        return 0, err
    }
    id, _ := result.LastInsertId()
    return uint(id), nil
}

// Update with conditions
func UpdateUserStatus(ctx context.Context, id uint, status int) error {
    _, err := dao.User.Ctx(ctx).
        Data(do.User{Status: status}).
        Where(dao.User.Columns().Id, id).
        Update()
    return err
}

// Delete
func DeleteUser(ctx context.Context, id uint) error {
    _, err := dao.User.Ctx(ctx).
        Where(dao.User.Columns().Id, id).
        Delete()
    return err
}
```

### ❌ Incorrect Pattern
```go
// Don't use g.DB() directly when DAO is available
db := g.DB()
db.Model("user").Where("id", 1).One() // Use dao.User.Ctx(ctx) instead

// Don't hard-code column names
dao.User.Ctx(ctx).Where("user_id", 1) // Use Columns().Id
```

## 4. Transactions

Use `Transaction` for atomic operations:

```go
func TransferMoney(ctx context.Context, fromId, toId uint, amount int) error {
    return dao.Account.Transaction(ctx, func(ctx context.Context, tx gdb.TX) error {
        // Deduct from sender
        _, err := dao.Account.Ctx(ctx).
            Data(g.Map{"balance": gdb.Raw("balance - ?", amount)}).
            Where(dao.Account.Columns().Id, fromId).
            Where(dao.Account.Columns().Balance + " >= ?", amount).
            Update()
        if err != nil {
            return err
        }
        
        // Add to receiver
        _, err = dao.Account.Ctx(ctx).
            Data(g.Map{"balance": gdb.Raw("balance + ?", amount)}).
            Where(dao.Account.Columns().Id, toId).
            Update()
        return err
    })
}
```

## 5. Complex Queries

### Join Queries
```go
type UserWithProfile struct {
    entity.User
    ProfilePic string `json:"profile_pic"`
}

func GetUserWithProfile(ctx context.Context, id uint) (*UserWithProfile, error) {
    var result *UserWithProfile
    err := dao.User.Ctx(ctx).
        Fields("u.*, p.pic as profile_pic").
        As("u").
        LeftJoin("profile p", "p.user_id = u.id").
        Where("u.id", id).
        Scan(&result)
    return result, err
}
```

### With Relations (ORM Associations)
```go
type UserFull struct {
    entity.User
    Profile *entity.Profile `orm:"with:user_id=id"`
    Orders  []*entity.Order `orm:"with:user_id=id"`
}

func GetUserFull(ctx context.Context, id uint) (*UserFull, error) {
    var user *UserFull
    err := dao.User.Ctx(ctx).
        WithAll().
        Where(dao.User.Columns().Id, id).
        Scan(&user)
    return user, err
}
```

### Pagination
```go
func ListUsersPaged(ctx context.Context, page, size int) ([]*entity.User, int, error) {
    var users []*entity.User
    count, err := dao.User.Ctx(ctx).
        Page(page, size).
        ScanAndCount(&users, true)
    return users, count, err
}
```

## 6. Soft Delete

GoFrame supports soft delete with `DeletedAt` field:

```go
// In config, enable soft delete
gfcli:
  gen:
    dao:
    - softTime:        true
      softTimeField:   "deleted_at"
```

```go
// This will set deleted_at instead of hard delete
dao.User.Ctx(ctx).Where("id", 1).Delete()

// Query automatically excludes soft-deleted records
dao.User.Ctx(ctx).All()

// Include soft-deleted records
dao.User.Ctx(ctx).Unscoped().All()
```

## Key Principles
- **Always use `Ctx(ctx)`**: Ensures tracing, timeout, and transaction propagation
- **DAO is Singleton**: Access tables via `dao.TableName`
- **Use `Columns()`**: Avoid hard-coding column names as strings
- **DO for mutations**: Use Domain Objects for Insert/Update to handle nil fields correctly
- **Entity for reads**: Entity structs are for query results only

## 7. Driver Import (Required from v2.1)

Drivers must be explicitly imported:

```go
import (
    _ "github.com/gogf/gf/contrib/drivers/mysql/v2"    // MySQL
    _ "github.com/gogf/gf/contrib/drivers/pgsql/v2"    // PostgreSQL
    _ "github.com/gogf/gf/contrib/drivers/sqlite/v2"   // SQLite
    _ "github.com/gogf/gf/contrib/drivers/mssql/v2"    // SQL Server
    _ "github.com/gogf/gf/contrib/drivers/oracle/v2"   // Oracle
    _ "github.com/gogf/gf/contrib/drivers/clickhouse/v2" // ClickHouse
)
```

## 8. Master/Slave Configuration

Read-write separation at application layer:

```yaml
database:
  default:
  - link: "mysql:root:password@tcp(master:3306)/db"
    role: "master"
  - link: "mysql:root:password@tcp(slave1:3306)/db"
    role: "slave"
  - link: "mysql:root:password@tcp(slave2:3306)/db"
    role: "slave"
```

```go
// Force master for write-after-read consistency
dao.User.Ctx(ctx).Master().Where("id", 1).One()

// Force slave for read
dao.User.Ctx(ctx).Slave().Where("status", 1).All()
```

## 9. Query Cache

Cache query results for read-heavy scenarios:

```go
// Cache for 1 hour
dao.User.Ctx(ctx).
    Cache(gdb.CacheOption{
        Duration: time.Hour,
        Name:     "user_list",
    }).
    All()

// Clear cache
dao.User.Ctx(ctx).
    Cache(gdb.CacheOption{
        Duration: -1, // Negative = clear cache
        Name:     "user_list",
    }).
    All()
```

## 10. Auto Time Fields

Auto-update `created_at`, `updated_at`, `deleted_at`:

```yaml
gfcli:
  gen:
    dao:
    - softTime:      true
      softTimeField: "deleted_at,created_at,updated_at"
```

Fields are automatically managed:
- `created_at`: Set on Insert
- `updated_at`: Set on Insert and Update  
- `deleted_at`: Set on Delete (soft delete)

## 11. Increment/Decrement

```go
// Increment
dao.User.Ctx(ctx).
    Where("id", 1).
    Increment("score", 10)

// Decrement  
dao.User.Ctx(ctx).
    Where("id", 1).
    Decrement("balance", 100)
```
