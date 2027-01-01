# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 操作 GitLab 的服务器（850+ 动作）**

用 Go 编写的 GitLab MCP 服务器，将 GitLab REST 与 GraphQL API 封装为最多 1,705 个动作，通过两个动态工具（查找/执行）或按域/按动作的工具表面暴露给 MCP 客户端。支持 stdio 与 HTTP 两种传输、OAuth、只读与安全模式（写操作先预览）、按名称排除工具及破坏性操作确认。默认启动上下文约 11,425 tokens，可用环境变量收窄为 1,994。以单二进制及 npm/PyPI/NuGet/Homebrew/winget/Docker 多渠道分发，MIT 许可。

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

- 两个动态工具覆盖最多 1,705 个 GitLab 动作，自动检测实例与订阅层级
- 只读模式与安全模式（写操作预览）、破坏性操作前确认
- stdio/HTTP 双传输，HTTP 模式支持 OAuth 与多凭据隔离
- 发布物带签名校验和、SBOM 与构建来源证明

## 适用场景

- 让 Claude/Cursor 等客户端用自然语言审查合并请求、排查流水线失败
- 通过 AI 助手批量管理 issue、生成版本发布说明
- 团队共享部署一个 HTTP MCP 服务器并隔离各成员凭据

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L1: GitLab MCP Server: GitLab for your AI assistant, one action catalog, three MCP tool surfaces
> L13: **All of GitLab for your AI assistant.** Up to 1,705 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2f4570cf1218` · [字段定义](../../DATASET.md)*
