# Astrix-Labs/papez

⭐ 33 · Python · AGPL-3.0 · 推送 2026-11-01 · [GitHub](https://github.com/Astrix-Labs/papez) · [官网](https://papez.ai) · 组织维护

**AI agent 的因果图记忆库：打分、关联、主动遗忘**

核心 Python 库，为 AI agent 提供记忆的打分引擎（relevance × connectivity × reactivation 乘法公式）、因果图与生命周期管理。记忆通过传播激活检索，过时记忆被主动遗忘。包内含 stdio MCP server，无数据库依赖与 REST API，状态存于内存并可选持久化到 JSON；托管版（Postgres、REST MCP）单独提供。提供幂等写入、外部 ID、标签/引用校验、Mind Space 多人协作空间及 graceful 降级与重试约定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 乘法公式打分、传播激活检索与主动遗忘的 ACT-R 风格机制
- 原生 MCP server，含 20+ 记忆读写工具
- memory_amend 保留旧记忆的更正链（SUPERSEDES 边）与 external_id 幂等写入
- LoCoMo 85.55 ± 0.37（冻结协议，10 次运行）

## 适用场景

- 给 MCP 应用接入长期记忆并跨会话延续上下文
- 让 agent 记住事实之间的因果原因而非仅相似度召回
- 多用户空间中共享组织级记忆并管理权限

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L28: Papez is a scoring engine, causal graph, and lifecycle manager for AI memory. Memories are scored by a multiplicati
> L30: This package (`papez`) is the core library: an in-memory causal graph engine with optional JSON persistence, plus a

## 星数曲线

```mermaid
xychart-beta
    title "Astrix-Labs/papez 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-29", "2026-12-03", "2026-12-09"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-10 31 → 2026-12-09 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `202986f4f0ce` · [字段定义](../../DATASET.md)*
