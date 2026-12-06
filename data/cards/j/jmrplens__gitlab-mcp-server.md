# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手执行 GitLab 操作的 MCP 服务器**

用 Go 编写的 MCP 服务器，将 GitLab REST 与 GraphQL API 封装为两工具动态查找/执行模式，覆盖 850+（企业版 1,000+）操作，检测 GitLab 版本层级并适配目录。提供 stdio/HTTP 两种传输与 OAuth，支持只读模式、安全模式（写操作先预览）、按名排除工具与破坏性操作确认。默认启动上下文约 11,396 tokens（最小表面 1,994），并发布带签名校验和、SBOM 的二进制。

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

- 2 个动态工具覆盖 850+ GitLab 操作（企业版 1,000+），默认启动上下文 11,396 tokens
- stdio/HTTP 传输与 OAuth；HTTP 模式下各凭据相互隔离
- 只读模式、安全模式预览写入、破坏性操作前确认
- 发布物带签名校验和、SBOM 与构建溯源

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端用自然语言操作 GitLab 合并请求、流水线与 issue
- 只读方式让 AI 助手查询项目状态与生成发布说明
- 自托管 GitLab 实例与 GitLab.com 的接入

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L12: **All of GitLab for your AI assistant.** Up to 1,115 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5722b8bcbfed` · [字段定义](../../DATASET.md)*
