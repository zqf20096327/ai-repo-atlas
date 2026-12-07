# DevLoops-ai/unified-brain

⭐ 38 · Python · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/DevLoops-ai/unified-brain) · [官网](https://www.devloops.ai) · 个人维护

**给编码 agent 的 SQLite 持久记忆层，做低成本证据检索**

DevLoops 开源的编码 agent 感知层架构：为 agent 提供 SQLite 本地持久记忆，替代基于回合的 LLM 探索，将证据收集拆解为大量是非判断调用，再由任意 LLM 担任 writer 一次性生成答案。通过 MCP 运行在 Cursor、OpenCode、Claude Code 等宿主上，自称不是 harness 而是可插入任何 harness 的感知层。README 附带 xz 与 open62541 两个开源库及 GitHub 文档的评测数据，包含四种成本/速度档位，并声明能耗节省尚未实测。面向使用 AI 辅助软件工程、关注成本与上下文丢失问题的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite 持久记忆层，会话间不丢失上下文
- 将证据收集拆为数百个是非判断调用，writer 阶段可用任意 LLM
- 通过 MCP 接入 Cursor、OpenCode、Claude Code 等宿主
- 评测含四个档位，提供 evals/ 目录的基准数据

## 适用场景

- 在 Cursor/Claude Code 里为长任务提供不丢失的记忆
- 降低编码 agent 问答的成本与耗时
- 从代码库或 Markdown 文档快速检索答案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Unified-brain has the capability to be always up-to-date and to never depend from session memory, since all the inf
> L17: The agent spawned from unified-brain runs through MCP on Cursor, OpenCode or Claude Code etc. allowing you to use i
> L19: > So to be clear here: unified-brain is not a harness but a perception layer any harness plugs in!

## 星数曲线

```mermaid
xychart-beta
    title "DevLoops-ai/unified-brain 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-20", "2026-11-22", "2026-11-27", "2026-12-07"]
    y-axis "stars" 26 --> 39
    line [27, 34, 35, 37, 38, 38]
```

2026-11-02 27 → 2026-12-07 38（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3d20126f17ce` · [字段定义](../../DATASET.md)*
