# roborick/hermes-vault-memory

⭐ 37 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/roborick/hermes-vault-memory) · 个人维护

**为 Hermes agent 做的记忆方案横评与 Markdown 记忆插件**

本仓库包含两部分：一是针对 Hermes agent 的记忆方案 bake-off，通过 12+ 轮对比实验，用统一评测题目、Haiku/GPT 评审与误差区间，比较约 23 个记忆系统在本机历史与 LongMemEval-S 公开基准上的召回率、决策正确率与改写/变更事实题表现；二是从评测中产出的插件，以每会话一个 Markdown 笔记的形式存储，用 SQLite FTS5/BM25 本地全文检索，不存 AI 摘要、存储零 LLM 调用、检索约 22 毫秒。面向使用 Hermes agent 并需评估或选型记忆方案的用户。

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

- 12+ 轮对比实验，覆盖约 23 个记忆系统与统一上下文预算（33k）
- 附带的 vault 插件：Markdown 笔记 + SQLite FTS5/BM25 本地全文检索，零 LLM 调用存储
- 公开报告改写问题与变更事实题两类失败模式及实测分数
- 列出各系统最佳成绩对比表与每轮详细报告（REPORT.md/report/*.md）

## 适用场景

- 为 Hermes agent 选型或评估记忆插件
- 参考评测方法学设计自己的记忆系统对比实验
- 需要一个零成本、本地运行、精确检索会话历史的记忆插件

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A memory bake-off for the Hermes agent, and the plugin that came
> L9:  one Markdown note per session, searched with a local full-text index (SQLite FTS5/BM25). Across the rounds on that
> L55: |Markdown vault + SQLite FTS5/BM25|77%|33k context|6|

## 星数曲线

```mermaid
xychart-beta
    title "roborick/hermes-vault-memory 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 38
    line [21, 25, 28, 29, 30, 35, 36, 37, 36, 37, 37]
```

2026-12-10 21 → 2027-01-01 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `773fc94cecaf` · [字段定义](../../DATASET.md)*
