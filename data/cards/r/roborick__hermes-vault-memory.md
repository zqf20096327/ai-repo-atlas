# roborick/hermes-vault-memory

⭐ 37 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/roborick/hermes-vault-memory) · 个人维护

**为 Hermes agent 记忆系统做基准对比，并产出 Markdown 库记忆插件**

包含两部分：对约 23 个 Hermes agent 记忆系统进行多轮（round 1–10b）基准对比的测试报告，以及在对比中诞生的记忆插件——每个会话导出为一条 Markdown 笔记，用 SQLite FTS5/BM25 本地全文索引检索，存储零 LLM 调用、无服务器、数据留在本机。报告给出各系统在固定上下文预算、改写问题、变更事实、决策类问题等维度的得分与误差范围，并列出关键词改写匹配弱等局限。面向使用 Hermes agent 并需要为会话记忆选型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话一条 Markdown 笔记 + SQLite FTS5/BM25 本地全文检索，检索约 22 ms
- 存储零 LLM 调用、不存 AI 摘要，保留精确 ID，成本为零且全部本地
- 10 轮基准测试覆盖约 23 个记忆系统，含等上下文预算、改写问题、变更事实等维度
- 双评审（Haiku 与 GPT）一致性与误差范围报告

## 适用场景

- 为 Hermes agent 选择或搭建会话记忆方案前查看各系统实测对比
- 让 agent 通过本地全文检索找回历史会话中的精确细节（PR 号、命令、决策）
- 在不上传数据的前提下保持 agent 对过往工作的记忆

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A memory bake-off for the Hermes agent, and the plugin that came
> L9:  one Markdown note per session, searched with a local full-text index (SQLite FTS5/BM25). Across the rounds on that
> L121: - **Round 1** (REPORT.md) and **round 2** (report/ROUND2.md): first comparison,

## 星数曲线

```mermaid
xychart-beta
    title "roborick/hermes-vault-memory 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 38
    line [21, 25, 28, 29, 30, 35, 36, 37, 37]
```

2026-12-10 21 → 2026-12-19 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2d3dd790eff` · [字段定义](../../DATASET.md)*
