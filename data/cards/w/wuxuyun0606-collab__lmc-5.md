# wuxuyun0606-collab/lmc-5

⭐ 199 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/wuxuyun0606-collab/lmc-5) · [官网](https://wuxuyun0606-collab.github.io/lmc-5/) · 个人维护 · 中文 README

**为长期运行的 LLM agent 提供五轴长期记忆架构与实现**

LMC-5 提出五坐标记忆模型（事件归属 X、关联 Y、事实有效性 Z、经验记录 E、过夜巩固 M），让 agent 跨会话保持长期记忆。提供 SQLite + FTS5 的最小实现与 PostgreSQL/pgvector 参考实现，含两跳关系图召回管线、LLM 提议的海马体写入、人格策略与 VPS 7×24 部署形态。README 公布可复现实验结果，并说明部分坐标（X/E/M）未被核心回放测试覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五坐标记忆模型：X/Y/Z/E/M，覆盖事实更新、两跳关联与过夜巩固
- SQLite FTS5 最小实现与 PostgreSQL/pgvector 参考实现
- 两跳关系图召回：共享主题/事件边连接未含关键词的记录
- AML.2 竞赛结果与 LoCoMo 基线等可复现实验

## 适用场景

- 让跨会话对话的 agent 记住用户偏好与历史决策
- 需要保留旧事实历史同时标记当前事实的场景
- 为 agent 部署 SQLite 或 PostgreSQL/pgvector 记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: LMC-5 gives AI agents long-term memory across conversations. Open a new chat and your agent can pick up where you le
> L95: **Local storage**　Point writes, searches and scheduled checks at the same SQLite file. Persistent deployment
> L97: **PostgreSQL and Claude Code**　Verify full-text search with a sample record, then connect session archival and reca

## 星数曲线

```mermaid
xychart-beta
    title "wuxuyun0606-collab/lmc-5 星数(近 19 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 158 --> 202
    line [161, 162, 163, 172, 176, 180, 181, 183, 184, 185, 184, 186, 188, 195, 196, 197, 198, 199, 199]
```

2026-11-16 161 → 2026-12-23 199（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7a796fd676ba` · [字段定义](../../DATASET.md)*
