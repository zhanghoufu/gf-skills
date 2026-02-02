# GoFrame 常见问题 (FAQ)

常见问题排查指南，帮助快速解决开发中遇到的问题。

---

## 一、Go 基础问题

### 1. 程序异常崩溃，未被框架捕获

**问题**: 程序产生异常但未被 GoFrame 自动捕获

**原因**: 在新的 goroutine 中产生异常，框架无法自动捕获

**解决方案**:
```go
// ❌ 错误: 直接开 goroutine
go func() {
    // 这里的 panic 不会被框架捕获
}()

// ✅ 正确: 使用 grpool.AddWithRecover
import "github.com/gogf/gf/v2/os/grpool"

grpool.AddWithRecover(ctx, func(ctx context.Context) {
    // 业务逻辑
}, func(ctx context.Context, err error) {
    // 异常处理
})
```

---

### 2. JSON 输出时屏蔽敏感字段

**问题**: 需要在 JSON 输出时隐藏某些字段（如密码）

**解决方案**: 使用结构体嵌套 + `omitempty`
```go
type User struct {
    Pwd string `json:"pwd"`
    Age int    `json:"age"`
}

type UserOut struct {
    User
    Pwd *struct{} `json:"pwd,omitempty"` // 字段名必须一致
}

// 使用
u := User{Pwd: "123", Age: 18}
out := UserOut{User: u}
// 输出: {"age": 18}  // pwd 被隐藏
```

---

## 二、配置与环境

### 1. 不同环境加载不同配置文件

**推荐方案**: 命令行参数指定配置文件
```bash
# 生产环境
./app --gf.gcfg.file=config-prod.toml

# 开发环境
./app --gf.gcfg.file=config-dev.yaml
```

**环境变量方式**:
```bash
export GF_GCFG_FILE=config-prod.toml
./app
```

> ⚠️ 不建议在代码中通过逻辑判断来切换配置文件

---

### 2. Linux 下 go build 连接超时

**错误**: `connection timed out` 或 `proxy.golang.org` 无法访问

**解决方案**: 设置国内代理
```bash
export GO111MODULE=on
export GOPROXY=https://goproxy.cn,direct

# 或写入 ~/.bashrc
echo 'export GOPROXY=https://goproxy.cn,direct' >> ~/.bashrc
source ~/.bashrc
```

---

### 3. gf 命令不存在

**Linux 解决方案**:
```bash
# 方法1: 手动复制
cp gf /usr/local/bin/
chmod +x /usr/local/bin/gf

# 方法2: 确保 $GOPATH/bin 在 PATH 中
export PATH=$PATH:$(go env GOPATH)/bin
```

**Windows 解决方案**:
1. 找到 `gf.exe` 所在目录 (通常在 `%GOPATH%\bin`)
2. 将该目录添加到系统环境变量 `PATH` 中
3. 重启终端

---

## 三、使用问题

### 1. gcron 与 HTTP Server 同时使用

**关键**: `gcron.Add` 必须在 `g.Server().Run()` 之前
```go
func main() {
    ctx := gctx.New()
    
    // ✅ 先注册定时任务
    gcron.AddSingleton(ctx, "*/5 * * * * *", func(ctx context.Context) {
        g.Log().Debug(ctx, "cron task running")
    })
    
    // 然后启动 HTTP Server (会阻塞)
    s := g.Server()
    s.Run()
}
```

---

### 2. glog 与 golang/glog 冲突

**错误**: `ERROR: logging before flag.Parse`

**原因**: 导入了官方的 `github.com/golang/glog` 而非 GoFrame 的日志组件

**解决方案**:
```go
// ❌ 错误
import "github.com/golang/glog"

// ✅ 正确
import "github.com/gogf/gf/v2/os/glog"
// 或使用
import "github.com/gogf/gf/v2/frame/g"
g.Log().Info(ctx, "message")
```

---

### 3. HTTP Server 出现 context cancel 错误

**原因** (v2.5+): 客户端取消请求时，服务端会收到 `context.Done` 信号

**说明**: 这是正常行为，客户端取消后服务端没必要继续执行

**处理建议**:
```go
// 在业务代码中检查 context
select {
case <-ctx.Done():
    return ctx.Err() // 提前返回
default:
    // 继续执行
}
```

---

## 四、GoFrame Struct Tag 汇总

| Tag | 用途 | 示例 |
|-----|------|------|
| `v` / `valid` | 数据校验 | `v:"required\|length:6,30"` |
| `p` / `param` | 请求参数绑定 | `p:"user_name"` |
| `d` / `default` | 默认值 | `d:"1"` |
| `orm` | ORM 字段映射 | `orm:"id,primary"` |
| `dc` / `description` | API 文档描述 | `dc:"用户名"` |
| `json` | JSON 字段名 | `json:"userName"` |
| `in` | 枚举值限制 | `in:"0,1,2"` |
| `sm` / `summary` | API 摘要 | `sm:"获取用户"` |
| `mime` | 响应类型 | `mime:"application/json"` |

---

## 五、数据库常见问题

详细 ORM 问题请参考: [ORM 常见问题](https://goframe.org/docs/core/gdb-faq)

### 快速排查清单

| 问题 | 检查点 |
|------|--------|
| 连接失败 | 驱动是否导入 `import _ "github.com/gogf/gf/contrib/drivers/mysql/v2"` |
| 查询无结果 | 是否使用了软删除，检查 `deleted_at` 字段 |
| 字段不更新 | 检查是否使用了 `OmitEmpty()` |
| 事务失败 | 是否使用了正确的 `ctx` 传递 |

---

## 六、兼容性问题

### 1. attribute.Any undefined

**原因**: OpenTelemetry 版本不兼容

**解决方案**:
```bash
go get go.opentelemetry.io/otel@latest
go mod tidy
```

### 2. v1.x 升级到 v2.x

**关键变更**:
- 模块路径: `github.com/gogf/gf` → `github.com/gogf/gf/v2`
- Context: 所有方法需要传 `ctx`
- 配置文件: 结构有变化

**升级命令**:
```bash
gf up        # 自动升级框架
gf fix       # 修复兼容性问题
```
