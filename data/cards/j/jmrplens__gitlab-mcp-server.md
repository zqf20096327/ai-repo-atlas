# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手经 MCP 操作 GitLab 的服务器（850+ 动作）**

用 Go 编写的 GitLab MCP 服务器，将 GitLab REST 与 GraphQL API 封装为动态的 find/execute 两工具目录，覆盖 850+ 动作（企业版 1,000+），按 GitLab 版本与实例自动适配目录。提供 stdio/HTTP 两种传输与 OAuth，支持只读模式、安全模式（写操作先预览）、按名排除工具与破坏性操作确认。默认启动上下文约 11,425 tokens，可通过环境变量压缩。通过 Docker、npm、PyPI、NuGet、Homebrew、winget 分发，也可下载 Claude Desktop 扩展。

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

- 两工具动态 find/execute 覆盖 850+ GitLab 动作（企业版 1,000+）
- 只读模式与安全模式（写操作先预览）等防护机制
- stdio/HTTP 双传输，HTTP 模式支持 OAuth
- 默认启动上下文 11,425 tokens，可降至 1,994

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端用自然语言执行 GitLab 操作
- 审查 merge request、排查 pipeline 失败、生成 release notes
- 为团队部署共享的 HTTP MCP 端点并隔离各成员凭证

## 场景标签

 · 领域:开发者工具/DevOps

## 证据(README 行号)

> L1: GitLab MCP Server: GitLab for your AI assistant, one action catalog, three MCP tool surfaces
> L13: **All of GitLab for your AI assistant.** Up to 1,638 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L23: - **Guard rails.** Read-only mode, safe mode (a preview of each write instead of the write), tools excluded by name

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-20"]
    y-axis "stars" 52 --> 59
    line [53, 54, 56, 57, 58, 58]
```

2026-11-21 53 → 2026-12-20 58（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0313761e318c` · [字段定义](../../DATASET.md)*
