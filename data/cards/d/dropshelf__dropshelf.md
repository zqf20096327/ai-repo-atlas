# dropshelf/dropshelf

⭐ 54 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/dropshelf/dropshelf) · [官网](https://dropshelf.ai) · 组织维护

**自托管的 agent 产物发布平台：集中存放、分享与迭代 agent 产出**

一个自托管平台，用于存放 AI agent 生成的仪表盘、报告与原型：agent 通过 MCP、CLI、REST API 或仪表盘发布内容（drop），每次发布形成版本，同事登录后可在页面精确位置钉住评论，agent 读取后发布修复版本。支持 Postgres/Snowflake 查询与 MCP server 连接器，凭据留在服务器端；权限由 OIDC 登录与成员管理控制。部署依赖 Docker 与 make，可在 Kubernetes 或单机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 CLI、MCP、REST API 或仪表盘发布，每次发布为一个版本
- 页面精确位置的评论与变更请求，可由 agent 读取并修复
- drop 可查询 Postgres/Snowflake 或调用 MCP server 工具，凭据留在服务器
- 完整 CLI：push/publish/pull，提供 macOS/Linux/Windows 签名版本

## 适用场景

- 让 agent 把生成的仪表盘发布到公司内部 shelf，供同事查看与反馈
- 团队通过钉评论的方式给 agent 提迭代意见
- 自托管环境下管理 agent 产出的版本与访问权限

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L18: your terms: your infrastructure, your login, your data. Any agent and any model can publish to it, so
> L41:  What dropshelf works with. Publish from AI agents over MCP, from a terminal or CI with the CLI, from scripts over 
> L97: Paste one line into Claude Code, Codex or any agent with a terminal:

## 星数曲线

```mermaid
xychart-beta
    title "dropshelf/dropshelf 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 17 --> 57
    line [20, 29, 33, 36, 41, 44, 54]
```

2026-12-12 20 → 2026-12-18 54（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `89c1b38d473b` · [字段定义](../../DATASET.md)*
