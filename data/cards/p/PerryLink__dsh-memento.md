# PerryLink/dsh-memento

⭐ 147 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**给 DeepSeek Harness 提供审批门控、可审计的跨会话记忆插件**

DeepSeek Harness 的社区插件，通过 ctx.memory 能力接缝提供跨会话记忆：user/agent 两轨 × 两层 × 按 agentPreset 隔离，每层设硬字符预算；所有写入经服务内审批门并记入审计表，下次会话首次 assemble 注入冻结快照。存储为本地 SQLite（node:sqlite，零原生编译），核心插件零网络零凭据。附带 memory/memory_recall 工具、/memory 命令、Web 面板与默认只读的 stdio MCP 服务器。依赖 DSH >=0.2.2 <0.4.0 与 Node 24/26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有写路径经审批 waterfall，writePolicy 对模型不可见，被拒写入也记审计
- 两轨×两层硬字符预算，写满返回 BUDGET_EXCEEDED，不静默截断
- 本地 SQLite 存储（WAL、0600 权限），核心零网络零凭据零遥测
- 内置 mem0、hermes-memory-md、claude-code-memory-md 三个纯数据适配器

## 适用场景

- 让 DeepSeek Harness 的 agent 在多个会话间保留有出处的记忆
- 需要每次记忆写入留审计痕、可人工审批的团队工作流
- 通过 MCP 客户端以只读方式检索本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L31: `dsh-memento` 为 DeepSeek Harness 提供**有界、可审计、可移植、需权限**的本地记忆能力接缝：`user` / `agent` 两条轨道 × `user-global` / `workspace` 

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 145 --> 148
    line [146, 147, 147]
```

2026-11-24 146 → 2026-12-23 147（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ea6fb980824b` · [字段定义](../../DATASET.md)*
