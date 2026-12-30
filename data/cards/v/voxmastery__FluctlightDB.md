# voxmastery/FluctlightDB

⭐ 13 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/voxmastery/FluctlightDB) · [官网](https://github.com/voxmastery/FluctlightDB) · 个人维护

**为 AI agent 提供记忆读写与线索召回的嵌入式数据库引擎**

以 Rust 为核心、面向 AI agent 的嵌入式记忆数据库，通过 experience()/activate()/checkpoint() 三个原生操作实现写记忆、按线索召回与持久化，带来源可信度（verified 证据优先于聊天）与引擎内整理机制。内置纯 Rust 语义召回（无 API key），支持 MCP 与 LangChain/LlamaIndex/OpenAI Agents 集成，提供本地 Unix-socket 多 agent 协调总线。基准数字为维护者自报，README 明示待独立复现。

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

- memory-native 操作契约：experience()/activate()/checkpoint()
- 内置纯 Rust 语义召回，无需 API key；混合召回含 FTS5+向量+图扩展
- provenance 机制：verified 证据在排序中高于聊天
- 提供 MCP 集成与本地多 agent Swarm Bus

## 适用场景

- 让 agent 在重启后保留经验记忆
- 用户换不同说法提问时仍能召回已存记忆
- 区分工具/文件输出与聊天内容的可信度排序
- 多 agent 单机并行协作并共享记忆目录

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Embedded memory database for AI agents** — `experience()` / `activate()` / `checkpoint()`, Rust core, one brain di
> L70: None of them give you a **database engine whose native operations are memory operations**:
> L90: 1. **`experience()` / `activate()` / `checkpoint()`** — memory-native contract, not `INSERT` + ANN glue.

## 星数曲线

```mermaid
xychart-beta
    title "voxmastery/FluctlightDB 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `932fb7e944bf` · [字段定义](../../DATASET.md)*
