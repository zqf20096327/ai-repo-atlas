# PerryLink/dsh-memento

⭐ 148 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供审批门控、可审计的跨会话记忆插件**

DeepSeek Harness 社区插件，实现 ctx.memory 能力接缝：基于 node:sqlite 的本地零依赖存储（WAL、0600 权限），提供 memory/memory_recall 工具、/memory 命令、冻结快照系统提示注入，以及默认只读的 stdio MCP 服务器。写入走审批 waterfall（writePolicy ask/auto/off），每轨每层设硬字符预算，被拒写入同样记入审计表。核心零网络、零凭据、零遥测。需 DSH >=0.4.0-alpha.1 与 Node 24/26，模型任意。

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

- 服务内审批门：所有写路径经审批 waterfall，被拒写入也入审计表
- 两轨 × 两层 × agentPreset 隔离的硬字符预算，写满返回 BUDGET_EXCEEDED 不静默截断
- 冻结快照注入与 [source:...][scope:...] 来源标签的投毒防护
- 内置 mem0/hermes/claude-code 三个纯数据适配器与公开 protocol v1

## 适用场景

- 让 AI agent 跨会话保留经过人工审批的记忆条目
- 需要审计链的场景下追踪每次记忆写入与审批决定
- 通过 MCP 客户端（如 Claude Desktop）只读检索本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的类型安全 `ctx.memory` 能力接缝与本地 SQLite 提供方（`node:sqlite`、WAL、`0600`，默认 `$DSH_HOME/dsh-memento/memory
> L31: `dsh-memento` 为 DeepSeek Harness 提供**有界、可审计、可移植、需权限**的本地记忆能力接缝：`user` / `agent` 两条轨道 × `user-global` / `workspace` 
> L189: |Harness|DeepSeek Harness `>=0.4.0-alpha.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-alpha.1`，2026-12-24；详见 docs/compatibility.md

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-25", "2026-12-27"]
    y-axis "stars" 146 --> 149
    line [147, 148, 148]
```

2026-11-28 147 → 2026-12-27 148（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3ec2cd12574b` · [字段定义](../../DATASET.md)*
