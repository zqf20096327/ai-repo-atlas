# jmrplens/gitlab-mcp-server

⭐ 57 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 执行 GitLab 操作的服务器**

以 Go 编写的 GitLab MCP 服务器，把 850+（企业版 1,000+，README 称最高 1,655）个 GitLab REST/GraphQL 动作收敛为默认两个工具（find/execute），支持 Free/CE 到 Ultimate 各版本及自管实例与 GitLab.com。提供 stdio（桌面客户端）与 HTTP（含 OAuth、多凭证隔离）两种传输方式，带只读模式、安全模式（写操作先预览）、按名称排除工具与破坏性操作确认。默认启动上下文约 11,425 tokens，可用环境变量切到 minimal。分发覆盖 npm/PyPI/NuGet/Homebrew/winget/Docker 及 .mcpb 扩展。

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

- 两个动态工具覆盖 850+ GitLab 动作（README 称最高 1,655）
- 只读模式、安全模式预览与破坏性操作确认等防护
- stdio 与 HTTP/OAuth 两种传输，HTTP 模式凭证隔离
- 提供签名校验和、SBOM 与构建来源证明

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端用自然语言完成 MR 评审、流水线排查
- 批量查询与生成跨版本 release notes
- 自托管部署为团队共享的 GitLab AI 网关

## 场景标签

 · 领域:开发工具/DevOps 集成

## 证据(README 行号)

> L13: **All of GitLab for your AI assistant.** Up to 1,655 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `75d775b5cb00` · [字段定义](../../DATASET.md)*
