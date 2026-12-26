# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 执行 850+ GitLab 操作的服务器**

以 Go 编写的自包含二进制 MCP 服务器，将 GitLab REST 与 GraphQL API 的 1,655 个操作封装为 2 个动态发现/执行工具，覆盖 Free 至 Ultimate 各版本及自管/GitLab.com 实例。默认启动上下文 11,425 tokens（minimal 模式 1,994）。提供只读模式、safe 预览模式、按名排除工具与破坏性操作确认；支持 stdio/HTTP 传输与 OAuth，发布物带签名校验和 SBOM。MIT 许可，由个人维护。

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

- 2 个工具动态覆盖 850+ GitLab 操作（企业版 1,000+）
- 只读/safe 模式与破坏性操作确认等防护机制
- 多渠道分发：npm、PyPI、NuGet、Homebrew、winget、Docker
- 支持 stdio 与 HTTP 传输，含 OAuth 与托管公共实例

## 适用场景

- 在 Claude/Cursor/VS Code 中用自然语言审查 MR、排查流水线失败
- 让 AI 助手批量管理 issue、生成版本发布说明
- 自托管 GitLab 实例的 AI 化运维操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **All of GitLab for your AI assistant.** Up to 1,655 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L24: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-22", "2026-12-26"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 57, 57]
```

2026-11-27 56 → 2026-12-26 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `91784d1d4f9c` · [字段定义](../../DATASET.md)*
