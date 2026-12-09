# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**给 AI 助手接入 GitLab 操作能力的 MCP 服务器**

以 Go 编写的单一二进制 MCP 服务器，通过两个动态发现/执行工具覆盖 850+ GitLab 操作（企业版达 1,000+），支持 stdio 与 HTTP 两种传输及 OAuth。提供 read-only、safe mode（写入前预览）、按名称排除工具与破坏性操作确认等防护；默认启动上下文约 11,396 tokens，可降至 1,994。安装覆盖 Docker、npm、PyPI、NuGet、Homebrew、winget 及 Claude Desktop 扩展，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2 个工具动态发现/执行 850+ GitLab 操作（企业版 1,000+）
- read-only 与 safe mode 等安全防护，破坏性操作前需确认
- 默认启动上下文 11,396 tokens，minimal 模式 1,994
- 多渠道分发：Docker/npm/PyPI/NuGet/brew/winget/.mcpb，附 SBOM 与签名校验

## 适用场景

- 让 Claude/Cursor/VS Code 等客户端用自然语言操作 GitLab
- 审查合并请求、排查流水线失败、批量生成发布说明
- 团队共享部署：HTTP 模式下按凭证隔离访问 GitLab

## 场景标签

 · 领域:开发者工具/DevOps

## 证据(README 行号)

> L12: **All of GitLab for your AI assistant.** Up to 1,640 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L23: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-09"]
    y-axis "stars" 46 --> 59
    line [47, 48, 49, 51, 52, 53, 54, 56, 57, 58, 58]
```

2026-11-10 47 → 2026-12-09 58（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `14deb2829298` · [字段定义](../../DATASET.md)*
