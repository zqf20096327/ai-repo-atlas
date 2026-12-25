# jmrplens/gitlab-mcp-server

⭐ 57 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**给 AI 助手接入 GitLab 的 MCP 服务器，覆盖 1651 个操作**

一个用 Go 编写的 GitLab MCP 服务器，把 GitLab REST 与 GraphQL API 封装为最多 1,651 个操作的动作目录，通过两个动态发现/执行工具暴露给 Claude、Cursor、VS Code、Codex 等 MCP 客户端。默认两工具模式的启动上下文约 11,425 tokens，可切 minimal 档降至 1,994。提供只读模式、safe 模式（写操作预览）、按名排除工具与破坏性操作确认等护栏；支持 stdio 与 HTTP 两种传输，HTTP 模式支持 OAuth。按 MIT 许可发布，提供签名校验和、SBOM 与构建溯源。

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

- 两个动态工具覆盖最多 1,651 个 GitLab 操作（Free 到 Ultimate 各版本）
- 只读模式、safe 模式与破坏性操作前确认等护栏
- stdio/HTTP 两种传输，HTTP 模式支持 OAuth
- 分发形式包括 npm/PyPI/NuGet/Homebrew/winget/Docker 与 Claude Desktop 扩展

## 适用场景

- 让 Claude 或 Cursor 用自然语言审查 merge request、分析流水线失败原因
- 通过对话列出分配给自己的 issue、生成版本发布说明
- 为团队部署共享的 HTTP MCP 端点并隔离各用户凭证

## 场景标签

 · 领域:开发者工具/AI 编码助手基础设施

## 证据(README 行号)

> L1: GitLab MCP Server: GitLab for your AI assistant, one action catalog, three MCP tool surfaces
> L13: **All of GitLab for your AI assistant.** Up to 1,651 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L24: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-05", "2026-12-22", "2026-12-25"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 57, 57]
```

2026-11-26 56 → 2026-12-25 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79b1df0284bf` · [字段定义](../../DATASET.md)*
