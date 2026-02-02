---
name: gf-skills
description: |
  Comprehensive knowledge base for the GoFrame (GF) modular, high-performance Go development framework.

  **Use this skill when:**
  - Building Web applications using GoFrame (Controller → Service → Logic → DAO architecture)
  - Implementing database operations with `gdb` and GoFrame ORM
  - Using `gf-cli` for code generation (DAO, Service, Controller, PB)
  - Developing microservices with gRPC and service discovery
  - Adding middleware, validation, and configuration management
  - Troubleshooting GoFrame issues or understanding framework conventions

  **Features:**
  - Complete pattern guides with ✅ correct and ❌ incorrect examples
  - Strict adherence to GoFrame "Design by Interface" and "Layered Architecture"
  - Specialized workflows for CLI tool integration
license: MIT
allowed-tools:
  - Read
  - Grep
  - Glob
---

# GoFrame Skills for AI Agents

This skill provides comprehensive GoFrame framework knowledge, optimized for AI agents helping developers build high-quality, maintainable Go applications.

## 🎯 When to Use This Skill

Invoke this skill when working with GoFrame:
- **Creating Web Services**: Routing, controllers, business logic, and API documentation
- **Database Persistence**: ORM, DAO generation, transactions, and data modeling
- **Microservices**: gRPC definitions, client/server implementation, and discovery
- **CLI Automation**: Mastering `gf gen dao`, `gf gen service`, and other automation
- **Project Structure**: Following the standard single-repo or mono-repo templates

## 📚 Knowledge Structure

This skill organizes GoFrame knowledge into focused modules. **Load specific guides as needed**:

### Pattern Guides (Detailed Reference)

| Guide | File | When to Load |
|-------|------|--------------|
| Core Components | [core-patterns.md](references/core-patterns.md) | Framework design principles, gcfg, glog, gerror, gvalid, gconv, gcache, gcmd, gview, gi18n, gres |
| Components List | [components-list.md](references/components-list.md) | Complete component reference with all packages |
| Web Development | [web-patterns.md](references/web-patterns.md) | Creating HTTP endpoints, API definitions, middleware |
| Database & ORM | [database-patterns.md](references/database-patterns.md) | DAO operations, transactions, queries |
| CLI Automation | [cli-patterns.md](references/cli-patterns.md) | Using gf-cli for code generation |
| Microservices | [micro-patterns.md](references/micro-patterns.md) | gRPC services, service discovery |
| Deployment | [deployment.md](references/deployment.md) | Standalone, proxy, containerized deployment |

### Supporting Resources

| Resource | File | Purpose |
|----------|------|---------|
| FAQ | [faq.md](references/faq.md) | Common issues and solutions |
| Other Resources | [other-resources.md](references/other-resources.md) | Dev environment, v1→v2 migration, printf, signals |
| Best Practices | [best-practices/overview.md](best-practices/overview.md) | Error handling, logging, configuration |
| Troubleshooting | [troubleshooting/common-issues.md](troubleshooting/common-issues.md) | Common CLI errors, ORM issues |

## ⚡ Key GoFrame Components

### Core Modules
- `ghttp` - HTTP server with routing, middleware, and session management
- `gdb` - ORM with DAO pattern, context-aware operations
- `gcfg` - Configuration management (YAML, TOML, JSON)
- `glog` - Structured logging with context propagation
- `gerror` - Error handling with stack traces and error codes
- `gvalid` - Struct validation with custom rules

### CLI Commands (`gf` tool)
| Command | Purpose |
|---------|---------|
| `gf init` | Initialize new project |
| `gf gen dao` | Generate DAO/DO/Entity from database |
| `gf gen service` | Generate service interfaces from logic |
| `gf gen ctrl` | Generate controller from API definitions |
| `gf gen pb` | Generate protobuf Go files |
| `gf gen pbentity` | Generate protobuf entity from database |
| `gf run` | Hot-reload development |
| `gf build` | Cross-platform compilation |

## 🏗️ Standard Project Structure

```
project/
├── api/                    # API definitions (g.Meta tags)
│   └── module/v1/
├── internal/
│   ├── cmd/                # Application entry (cmd.go)
│   ├── controller/         # HTTP/gRPC handlers
│   ├── logic/              # Business logic (implementations)
│   ├── service/            # Service interfaces (generated)
│   ├── dao/                # Data Access Objects (generated)
│   └── model/
│       ├── do/             # Domain Objects (generated)
│       └── entity/         # Entity structs (generated)
├── manifest/
│   ├── config/             # Configuration files
│   └── deploy/             # Deployment configs
├── hack/
│   └── config.yaml         # CLI tool configuration
└── main.go
```

## ✅ Core Principles

### Always Follow
- **Design by Interface**: Implement logic in `internal/logic/`, generate interfaces in `internal/service/`
- **Layered Decoupling**: API → Controller → Service/Logic → DAO → Database
- **CLI-First**: Use `gf gen` commands, never hand-write boilerplate
- **Context Propagation**: Always pass `ctx context.Context` through all layers
- **g.Meta Tags**: Use metadata for routing and automatic OpenAPI documentation

### Never Do
- Put business logic in controllers or DAOs
- Manually create service interfaces (use `gf gen service`)
- Hard-code database column names (use `dao.Table.Columns()`)
- Skip validation in API request structs
- Ignore error wrapping (use `gerror.Wrap()`)

## 🔗 Integration with GoFrame AI Ecosystem

| Tool | Purpose | Best For |
|------|---------|----------|
| **gf-ai-context** | Lightweight AI instructions (~5KB) | Quick reference, task routing |
| **gf-skills** (this) | Comprehensive knowledge base | Deep learning, detailed patterns |
| **gf-mcp** | MCP execution tools | Automated code generation |

## 📖 Official Resources

- **Website**: [goframe.org](https://goframe.org)
- **GitHub**: [github.com/gogf/gf](https://github.com/gogf/gf)
- **Web Development**: [goframe.org/docs/web](https://goframe.org/docs/web)
- **Microservices**: [goframe.org/docs/micro-service](https://goframe.org/docs/micro-service)
- **CLI Tools**: [goframe.org/docs/cli](https://goframe.org/docs/cli)
- **Quick Start**: [goframe.org/quick](https://goframe.org/quick)
