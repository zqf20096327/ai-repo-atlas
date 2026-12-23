# jmrplens/gitlab-mcp-server

⭐ 57 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jmrplens/gitlab-mcp-server) · [官网](https://docs.jmrp.io/gitlab-mcp-server/) · 个人维护

**面向 AI 助手的 GitLab MCP 服务器：2 工具覆盖 1651 项 GitLab 操作**

以单一二进制/容器形式提供的 MCP 服务器，将 GitLab REST 与 GraphQL API 封装为最多 1,651 项动作的目录，默认暴露 2 个动态 find/execute 工具以压低启动上下文 token 占用（可切 minimal 表面），支持逐域或逐动作的工具表面。提供只读、安全预览、写前确认与按名排除等护栏；通过 GitLab personal/project/group token 或 OAuth 鉴权，自动检测 Free/CE 到 Ultimate 的实例层级。发布带签名校验和、SBOM 与构建溯源，MIT 许可。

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

- 2 个动态工具覆盖最多 1,651 项 GitLab REST/GraphQL 动作，默认启动上下文 11,425 tokens
- 只读模式、安全模式（写操作预览）与破坏性操作前确认等护栏
- stdio 与 HTTP 两种传输，含 OAuth，适配 Claude Desktop、Cursor、VS Code 等 MCP 客户端
- 发布制品带签名 checksum、SBOM 与构建溯源

## 适用场景

- 让 AI 助手用自然语言审查 merge request 或诊断流水线失败原因
- 为团队提供共享部署的 GitLab MCP HTTP 服务并隔离各用户凭证
- 在本地桌面客户端中通过 stdio 接入自托管 GitLab 实例

## 场景标签

 · 领域:开发者工具/API 网关

## 证据(README 行号)

> L13: **All of GitLab for your AI assistant.** Up to 1,651 actions over GitLab's REST and GraphQL APIs, from Free to Ulti
> L24: - **Three surfaces, two transports.** Two discovery tools by default, one tool per domain or one per action; stdio 

## 星数曲线

```mermaid
xychart-beta
    title "jmrplens/gitlab-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-22", "2026-12-23"]
    y-axis "stars" 53 --> 59
    line [54, 56, 57, 58, 57, 57]
```

2026-11-24 54 → 2026-12-23 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `95a13d30a52b` · [字段定义](../../DATASET.md)*
