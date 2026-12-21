# fjwood69/mori

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/fjwood69/mori) · [官网](https://moriapp.dev/) · 个人维护

**AI 编码 agent 的治理化共享记忆层：跨会话与多实例留存决策**

以 MCP server 形式运行的自托管共享记忆层，面向使用 AI 编码 agent 的个人与团队。各 agent 实例通过生命周期钩子把会话事件发送到共享服务器，dream pipeline 用 LLM 把事件蒸馏为结构化候选记忆，经人工审核队列确认后进入 canonical 存储；/brief 在会话开始按 provenance 范围注入上下文，避免跨仓库的记忆串扰。支持 SQLite FTS5/Postgres、Web 仪表盘、按能力分级的 API key 与写审计。作者明确说明它不控制 agent 行为，强制执行是其计划中的下一层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带 provenance 范围的会话注入（MORI_BRIEF_SCOPE），用于限定记忆在哪些仓库生效
- dream pipeline 提议 + 人工 trusted-dreamer 审核的机器提议/人工裁决机制
- 治理能力：读写/dreamer 角色分级的 API key、版本化、回滚、归因与写审计
- 支持 Claude Code、Cursor、Codex、OpenCode、Google Antigravity、Cline 六个平台接入

## 适用场景

- 团队多个 agent 实例共享彼此的决策与部署假设
- 防止一个仓库的经验被错误套用到另一个仓库（retrieval interference）
- 把 PDF、图片、git 记录、转录等资料摄入统一记忆库
- 在会话上下文压缩前后保留关键记忆不丢失

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: mori — A governed shared memory layer for AI coding agents
> L3: **Mori (森) — a governed shared-memory layer for AI coding agents.**
> L173: |**Governance**|Capability-scoped API keys (read/write/dreamer roles), versioning, trusted dreamers, rollback, att

## 星数曲线

```mermaid
xychart-beta
    title "fjwood69/mori 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-22 32 → 2026-12-21 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5ec3fccab8b3` · [字段定义](../../DATASET.md)*
