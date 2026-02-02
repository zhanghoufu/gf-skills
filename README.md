# gf-skills

**Language / 语言:** [English](README.md) | [简体中文](README_zh.md)

Comprehensive knowledge base for the GoFrame (GF) framework, optimized for AI coding assistants.

## Overview

`gf-skills` provides detailed GoFrame development patterns and best practices. AI agents can reference this knowledge base to generate high-quality GoFrame code.

## Structure

```
gf-skills/
├── SKILL.md                        # Main entry point for AI agents
├── references/                     # Detailed pattern guides
│   ├── core-patterns.md            # Framework design, core components (52KB)
│   ├── components-list.md          # Complete component reference (35KB)
│   ├── web-patterns.md             # Controller/Logic/Service flow
│   ├── database-patterns.md        # DAO/DO/Entity and ORM usage
│   ├── cli-patterns.md             # gf-cli automation
│   ├── micro-patterns.md           # gRPC microservice patterns
│   ├── deployment.md               # Deployment strategies
│   ├── faq.md                      # Common issues and solutions
│   └── other-resources.md          # Dev env, v1→v2 migration, signals
├── best-practices/
│   └── overview.md                 # Error handling, logging, config
└── troubleshooting/
    └── common-issues.md            # Common errors and solutions
```

## Reference Files

| File | Size | Description |
|------|------|-------------|
| `core-patterns.md` | 52KB | Framework design principles, 13+ core components |
| `components-list.md` | 35KB | Complete GF component library reference |
| `web-patterns.md` | 8KB | HTTP server, routing, middleware, OpenAPI |
| `database-patterns.md` | 8KB | ORM, DAO, transactions, queries |
| `cli-patterns.md` | 5KB | gf-cli commands and code generation |
| `micro-patterns.md` | 7KB | gRPC, service discovery, registry |
| `deployment.md` | 9KB | Standalone, proxy, container deployment |
| `faq.md` | 5KB | Common issues and troubleshooting |
| `other-resources.md` | 7KB | Dev environment, migration, printf, signals |

## Usage

Point your AI assistant (Claude Code, Cursor, Windsurf) to `SKILL.md` for comprehensive GoFrame guidance.

## Key Features

- **Framework Design Principles**: Three-tier architecture, structured programming, context principles
- **Core Components**: gcfg, glog, gerror, gvalid, gconv, gcache, gcmd, gview, gi18n, gres
- **Web Development**: HTTP server, routing, middleware, validation, OpenAPI
- **Database & ORM**: DAO pattern, transactions, soft delete, model associations
- **Microservices**: gRPC, service discovery, registry integration
- **Deployment**: Standalone, Nginx proxy, Docker/Kubernetes

## Related Projects

- [gf-ai-context](https://github.com/zhanghoufu/gf-ai-context/) - Lightweight AI instructions
- [gf-mcp](https://github.com/zhanghoufu/gf-mcp/) - MCP execution tools

## License

MIT
