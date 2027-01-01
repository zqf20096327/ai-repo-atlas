# xmpuspus/kb-arena

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xmpuspus/kb-arena) · [官网](https://pypi.org/project/kb-arena/) · 个人维护

**在自有文档上对比 19 种检索架构的评测工具**

KB Arena 将同一语料与问题集跑过 19 种内置检索策略（词法、稠密、图、混合、分层、重排等），记录检索质量、答案质量、延迟、成本与运行产物，支持置信区间与 Wilcoxon 显著性检验，并通过 GitHub Action 做检索回归门禁。提供 CLI、HTTP API、MCP server 四种使用方式。结果仅适用于该次运行命名的语料、问题与模型，不提供通用排行榜；图与混合策略需 Neo4j，部分策略需可选依赖组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 种内置检索策略对比，含配对统计检验与置信区间
- 证据包（evidence bundle）可引用，记录运行产物
- 四种运行方式：CLI、HTTP API、MCP server、GitHub Action 回归门禁
- BM25 基线无需 API key，内置 NIST SP 800-171 公共语料

## 适用场景

- 在搭建 RAG 之前用自有文档决定选哪种检索架构
- 语料、分块或模型变更后做检索质量回归检查
- 按阈值门禁拦截检索指标下降的 pull request

## 场景标签

`模型评测` `RAG` `知识图谱` · 领域:评测与运维

## 证据(README 行号)

> L11: KB Arena runs the same corpus and question set through 19 built-in retrieval strategies,
> L13: answer quality, latency, cost, and run artifacts, so you can decide which design fits your data
> L83:  an MCP client such as Claude Code or Codex. See
> L87:  ingests a corpus, builds an index, and fails a pull request when a named metric drops past a

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/kb-arena 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-01 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2b7b9f404908` · [字段定义](../../DATASET.md)*
