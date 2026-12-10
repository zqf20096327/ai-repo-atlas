# fjwood69/mori

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/fjwood69/mori) · [官网](https://moriapp.dev/) · 个人维护

**给 AI 编程代理提供带来源治理的共享记忆层**

Mori 是一个自托管的 MCP server，为 AI 编程代理（Claude Code、Cursor、Codex、OpenCode、Google Antigravity、Cline）提供跨会话、跨实例的共享记忆。核心机制：dream pipeline 从各实例的会话事件蒸馏候选记忆，须经人工审批（trusted dreamer）才进入规范库；provenance 范围控制（MORI_BRIEF_SCOPE）避免跨仓库的记忆污染，README 给出 20/20 与 0/20 的对比实验。支持 SQLite FTS5 或 Postgres 全文检索、Web 仪表盘、能力范围 API key、回滚与审计。README 明确其不控制代理行为，强制执行是未来工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- provenance 范围控制防止跨仓库记忆污染（README 给出对比实验数据）
- 机器提议、人工审批的策展队列（/review 源/diff/批准-拒绝界面）
- 能力范围的 API key（read/write/dreamer 角色）、版本化、回滚与写入审计
- 支持 SQLite FTS5 与 Postgres 两种存储及 NATS 跨设备消息

## 适用场景

- 团队多个 AI 编程代理实例间共享决策与上下文
- 防止代理在一个仓库的记忆被错误用于另一个仓库
- 对代理产生的记忆条目做人工审批与版本回滚

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mori (森) — a governed shared-memory layer for AI coding agents.**
> L129: **Claude Code — install as a plugin (recommended).** Inside Claude Code, run:
> L61: Mori gives every instance the same **shared picture**. Every coding agent instance sends

## 星数曲线

```mermaid
xychart-beta
    title "fjwood69/mori 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-11 32 → 2026-12-10 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `efdc015dfba1` · [字段定义](../../DATASET.md)*
