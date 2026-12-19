# roborick/hermes-vault-memory

⭐ 37 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/roborick/hermes-vault-memory) · 个人维护

**Hermes agent 的记忆方案横向评测及由此产出的 Markdown 库记忆插件**

仓库包含两部分：对约 22 个 Hermes agent 记忆系统进行八轮对比测试的评测框架（含统一问题集、Haiku 读取与判分、等上下文预算、LongMemEval-S 公开基准与长期影子测试），以及从中得出的纯 Markdown 库记忆插件：每个会话一条笔记，用 SQLite FTS5/BM25 本地全文索引检索，不存 AI 摘要、零 LLM 写入调用。README 同时报告各方案的局限（改述问题、已变更事实）与成本/延迟数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 22 个记忆系统、八轮对比、含等上下文预算与误差区间设置
- 附带的 vault 插件：每会话一条 Markdown 笔记 + SQLite FTS5/BM25 本地全文检索
- 存储零 LLM 调用、无服务器、毫秒级检索（约 22 ms）
- 含公开基准 LongMemEval-S 与持续运行的长期影子测试

## 适用场景

- 为 Hermes agent 选择或接入记忆系统前查看横向评测数据
- 以纯 Markdown 笔记加本地全文索引的方式给 agent 提供会话记忆
- 复用其评测框架测试其他 agent 记忆方案

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A memory bake-off for the Hermes agent, and the plugin that came
> L9:  session, searched with a local full-text index (SQLite FTS5/BM25). Across eight rounds and about 22 systems, no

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `378a29bd11c5` · [字段定义](../../DATASET.md)*
