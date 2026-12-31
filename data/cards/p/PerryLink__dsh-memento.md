# PerryLink/dsh-memento

⭐ 149 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供审批门控、可审计的跨会话记忆插件**

面向 DeepSeek Harness 的社区插件，通过 ctx.memory 能力接缝提供跨会话记忆：本地 SQLite 存储（node:sqlite、WAL、0600 权限），user/agent 两轨 × user-global/workspace 两层并按 agentPreset 隔离，每轨每层设硬字符预算。所有写入经服务内审批门（writePolicy: ask/auto/off）并记入审计表；下次会话同步注入冻结快照。提供 memory/memory_recall 工具、/memory 命令、只读抽屉面板与默认只读的 stdio MCP 服务器 dsh-memento-mcp。依赖 DSH >=0.4.0-rc.1 与特定 Node 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有写路径经服务内审批门，被拒写入同样记入审计表
- 两轨 × 两层硬字符预算，写满返回结构化错误不静默截断
- 冻结快照注入与 [source:...] [scope:...] 来源标签的投毒防护
- 内置 mem0、hermes-memory-md、claude-code-memory-md 三个适配器

## 适用场景

- 让 agent 跨会话记住架构约定等关键决策，且每次写入可审批
- 通过 MCP 客户端只读检索本地记忆库
- 团队要求 agent 记忆写入留审计痕的合规场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L35: `dsh-memento` 为 DeepSeek Harness 提供**有界、可审计、可移植、需权限**的本地记忆能力接缝：`user` / `agent` 两条轨道 × `user-global` / `workspace` 
> L87: - **服务内审批门不可绕过**：所有写路径（`add` / `replace` / `remove` / `seed`）均在 `ctx.memory` 服务内部经过审批 waterfall；`writePolicy`（`ask`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 146 --> 150
    line [147, 148, 149, 149]
```

2026-12-02 147 → 2026-12-31 149（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af3b46e008aa` · [字段定义](../../DATASET.md)*
