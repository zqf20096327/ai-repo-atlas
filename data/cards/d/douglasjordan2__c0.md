# douglasjordan2/c0

⭐ 25 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/douglasjordan2/c0) · 个人维护

**给 LLM 的外置记忆：双时态知识图谱与混合检索**

以 Rust 编写的 LLM 外置记忆层：将知识存储为 Neo4j 概念图谱（约 95,000 概念节点），检索采用精确匹配→BM25→混合（向量+关键词经 RRF 融合）的三级级联；每条事实携带记录时间与有效时间两个时间戳，支持 as-of 查询、supersede 与 invalidate。检索失败项进入反思循环，由本地 LLM 分类后提交/丢弃/排队人工审核。检索评估可用 recall@k 与 MRR 作为 CI 门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态存储：记录时间与有效时间分离，支持时间点查询与因果审计链
- 三级检索级联：exact → BM25 → 混合检索（RRF 融合）
- 自改进反思循环：死端查询由 LLM 分类为新概念提交、丢弃或人工审核
- c0 bench / c0 eval 提供 benchmark 与 recall@k、MRR 检索评估

## 适用场景

- 为跨会话的 LLM 助手提供可修正的持久记忆
- 需要按时间版本回答（同一问题不同年代答案不同）的知识检索
- 用合成语料 benchmark 验证结构化记忆相对向量 RAG 的效果
- 把检索评估接入 CI 作为回归门禁

## 场景标签

`知识图谱` `RAG` `模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An external memory for LLMs** — a bi-temporal knowledge graph with hybrid (keyword + vector) retrieval and a self-
> L29: - **Self-improving reflection loop.** When a lookup finds nothing, the dead end is queued, and an LLM classifies it
> L102: - **Rust** (2024 edition — 1.89+)

## 星数曲线

```mermaid
xychart-beta
    title "douglasjordan2/c0 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-21"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-22 23 → 2026-12-21 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `62d366a1ec82` · [字段定义](../../DATASET.md)*
