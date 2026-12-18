# jmrplens/gitlab-mcp-server

⭐ 58 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**让 AI 助手通过 MCP 执行 850+ GitLab 操作的服务器**

用 Go 编写的 GitLab MCP 服务器，把 GitLab REST 与 GraphQL API 封装为两个动态工具（find/execute）覆盖 1,638 个操作，按 GitLab 实例版本自动检测目录。提供 stdio 与 HTTP 两种传输及 OAuth，支持只读模式、safe 模式（写操作先预览）与破坏性操作确认。默认启动上下文 11,425 tokens，可用环境变量压缩到 1,994。分发为单二进制及 npm/PyPI/NuGet/Homebrew/winget/Docker 多渠道，附带公共托管实例。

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

- 两工具动态 find/execute 覆盖 850+ GitLab 操作（企业版 1,000+）
- 只读模式、safe 模式与破坏性操作前确认等防护机制
- stdio/HTTP 双传输，HTTP 模式支持 OAuth 与凭据隔离
- 发布物带签名校验和、SBOM 与构建溯源

## 适用场景

- 用自然语言让 Claude/Cursor 等 MCP 客户端审查 merge request、排查流水线失败
- 为团队部署共享的 GitLab AI 网关并按凭据隔离
- 生成两个版本之间的 release notes 或列出分配给自己的 issue

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: GitLab MCP Server: GitLab for your AI assistant, one action catalog, three MCP tool surfaces
> L13: **All of GitLab for your AI assistant.** Up to 1,638 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L24: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-18"]
    y-axis "stars" 51 --> 59
    line [52, 53, 54, 56, 57, 58, 58]
```

2026-11-19 52 → 2026-12-18 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `919bb7d9a78a` · [字段定义](../../DATASET.md)*
