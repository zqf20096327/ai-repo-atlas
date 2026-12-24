# manab-pr/dolphin

⭐ 8 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/manab-pr/dolphin) · 个人维护

**自托管上下文中枢：同步团队 AI 编码代理的共享工程知识**

以 Go + PostgreSQL 实现的自托管服务，通过 MCP 向 Claude Code、Codex、Cursor 等 MCP 客户端提供共享、版本化、经人工审批的工程上下文。经审批知识存于 Git，所有变更以提案形式由人工批准或拒绝；代理写入的 Notes 为未验证事实，可被人工提升为文档。上下文装配按任务提供固定文档、匹配的审批章节与相关 Notes，附引用并受大小预算约束。支持组织/项目/角色权限、代理与人工分离的令牌及审计日志。个人模式仅需单个二进制，团队模式需 PostgreSQL；无需模型，可选嵌入模型（本地 Ollama 或 OpenAI）支持语义检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经审批知识以 Git 管理，每次变更为人工审批的提案，支持历史、diff 与回滚
- 上下文装配附引用并受大小预算约束
- 组织/项目/角色权限、代理与人工分离令牌、全量审计日志
- 支持 OpenID Connect 单点登录与邀请码流程

## 适用场景

- 让团队成员各自的 AI 编码代理共享架构决策与代码约定
- 代理提出文档修改，人工审阅 diff 后批准或拒绝
- 自托管部署并在 Kubernetes 上运行团队知识中枢

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted context hub that keeps every developer's AI agents in sync: shared, governed, versioned engineering co
> L13: - **Context assembly** gives an agent the pinned documents, the best-matching approved sections and the relevant no
> L22: Everything runs on your infrastructure: for a team, one Go binary and PostgreSQL; for one person, the `dolphin` bin

## 星数曲线

```mermaid
xychart-beta
    title "manab-pr/dolphin 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-16 8 → 2026-12-24 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `eab72fd88fa5` · [字段定义](../../DATASET.md)*
