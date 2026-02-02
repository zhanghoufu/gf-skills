# gf-skills

**语言 / Language:** [简体中文](README_zh.md) | [English](README.md)

GoFrame (GF) 框架综合知识库，专为 AI 编码助手优化。

## 概述

`gf-skills` 提供详细的 GoFrame 开发模式和最佳实践。AI 代理可以参考此知识库生成高质量的 GoFrame 代码。

## 目录结构

```
gf-skills/
├── SKILL.md                        # AI 代理主入口
├── references/                     # 详细模式指南
│   ├── core-patterns.md            # 框架设计，核心组件 (52KB)
│   ├── components-list.md          # 完整组件参考 (35KB)
│   ├── web-patterns.md             # Controller/Logic/Service 流程
│   ├── database-patterns.md        # DAO/DO/Entity 和 ORM 使用
│   ├── cli-patterns.md             # gf-cli 自动化
│   ├── micro-patterns.md           # gRPC 微服务模式
│   ├── deployment.md               # 部署策略
│   ├── faq.md                      # 常见问题和解决方案
│   └── other-resources.md          # 开发环境，v1→v2 迁移，信号
├── best-practices/
│   └── overview.md                 # 错误处理，日志，配置
└── troubleshooting/
    └── common-issues.md            # 常见错误和解决方案
```

## 参考文件

| 文件 | 大小 | 描述 |
|------|------|------|
| `core-patterns.md` | 52KB | 框架设计原则，13+ 核心组件 |
| `components-list.md` | 35KB | 完整 GF 组件库参考 |
| `web-patterns.md` | 8KB | HTTP 服务器，路由，中间件，OpenAPI |
| `database-patterns.md` | 8KB | ORM，DAO，事务，查询 |
| `cli-patterns.md` | 5KB | gf-cli 命令和代码生成 |
| `micro-patterns.md` | 7KB | gRPC，服务发现，注册中心 |
| `deployment.md` | 9KB | 独立，代理，容器部署 |
| `faq.md` | 5KB | 常见问题和故障排除 |
| `other-resources.md` | 7KB | 开发环境，迁移，printf，信号 |

## 使用方法

将您的 AI 助手（Claude Code、Cursor、Windsurf）指向 `SKILL.md` 以获取全面的 GoFrame 指导。

## 主要特性

- **框架设计原则**: 三层架构，结构化编程，Context 原则
- **核心组件**: gcfg, glog, gerror, gvalid, gconv, gcache, gcmd, gview, gi18n, gres
- **Web 开发**: HTTP 服务器，路由，中间件，验证，OpenAPI
- **数据库 & ORM**: DAO 模式，事务，软删除，模型关联
- **微服务**: gRPC，服务发现，注册中心集成
- **部署**: 独立部署，Nginx 代理，Docker/Kubernetes

## 相关项目

- [gf-ai-context](https://github.com/zhanghoufu/gf-ai-context/) - 轻量级 AI 指令
- [gf-mcp](https://github.com/zhanghoufu/gf-mcp/) - MCP 执行工具

## 许可证

MIT
