# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 执行 1,600+ GitLab 操作的服务器**

用 Go 编写的 GitLab MCP 服务器：将 GitLab REST 与 GraphQL API 封装为最多 1,655 个动作的目录，默认以 2 个动态工具（发现/执行）暴露给 MCP 客户端，宣称启动上下文占用 11,425 tokens（可降至 1,994）。支持 stdio 与 HTTP 两种传输、HTTP 模式下的 OAuth，提供只读模式、写操作预览的安全模式、按名称排除工具与破坏性操作确认。自动检测 GitLab 版层（Free 至 Ultimate、自管理或 GitLab.com），提供 npm/PyPI/NuGet/Homebrew/winget/Docker 多渠道分发与签名校验、SBOM。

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

- 2 个动态工具覆盖 850+（企业版 1,000+）GitLab 动作
- 只读模式、安全模式（写操作预览）与破坏性操作前确认
- stdio/HTTP 双传输，HTTP 模式支持 OAuth 与凭据隔离
- 多渠道分发：npm、PyPI、NuGet、Homebrew、winget、Docker

## 适用场景

- 在 Claude Desktop、Cursor、VS Code 等 MCP 客户端中用自然语言操作 GitLab
- 让 AI 助手审查 merge request、排查流水线失败、生成发布说明
- 为团队部署共享的 HTTP 模式服务器并按用户隔离凭据

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L13: **All of GitLab for your AI assistant.** Up to 1,655 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L24: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-22", "2026-12-27", "2027-01-01"]
    y-axis "stars" 56 --> 59
    line [57, 58, 57, 58, 58]
```

2026-12-03 57 → 2027-01-01 58（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab9095a22be1` · [字段定义](../../DATASET.md)*
