# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 操作 GitLab 的服务器**

以单个自包含二进制提供的 GitLab MCP 服务器，通过两个动态工具（发现/执行）覆盖 850+ 项 GitLab 操作（企业版可达 1,388 项），自动检测版本与实例层级生成目录。支持 stdio 与 HTTP 两种传输、HTTP 模式下 OAuth，并提供只读模式、safe 模式（写入前预览）、按名称排除工具及破坏性操作确认等防护。默认启动上下文约 11,396 tokens，可用环境变量缩减至 1,994。安装覆盖 Docker、npm、PyPI、NuGet、Homebrew、winget 等渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个动态工具覆盖 850+ GitLab 操作（企业版 1,388 项）
- 只读模式与 safe 模式（写入前预览）等防护机制
- stdio/HTTP 两种传输，HTTP 模式支持 OAuth
- 提供签名校验和、SBOM 与构建溯源的可验证发布物

## 适用场景

- 让 Claude、Cursor 等 MCP 客户端用自然语言操作 GitLab
- 审查合并请求、分析流水线失败原因
- 批量查询与生成版本发布说明
- 团队共享部署一个带凭据隔离的 HTTP MCP 端点

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L1: GitLab MCP Server: GitLab for your AI assistant, one action catalog, three MCP tool surfaces
> L12: **All of GitLab for your AI assistant.** Up to 1,388 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L23: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 44 --> 59
    line [45, 47, 48, 49, 51, 52, 53, 54, 56, 57, 58, 58]
```

2026-11-06 45 → 2026-12-06 58（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3ec4094ce6d5` · [字段定义](../../DATASET.md)*
