# mhcurylo/ultrafine

⭐ 4 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mhcurylo/ultrafine) · 个人维护

**Rust/Python 嵌入式向量库：确定性 top-k 检索**

以 Rust 为核心、提供 Python 绑定的嵌入式向量数据库，无需 Docker 或守护进程，进程内运行。核心机制：向量双存储（内存 INT8 编码 + 磁盘 mmap INT16 精确编码），搜索用整数区间误差界做剪枝，剪枝规则经零公理 Lean 4 证明，结果与 INT16 暴力扫描精确一致。同一批记录和查询在任意插入顺序、线程数、批大小、CPU 架构下返回逐位相同的 id、顺序与分数，并提供 state_hash() 做快照断言。支持稠密、稀疏（SPLADE/BM25 权重）与 RRF 混合检索及预过滤查询。README 自述为单一维护者的早期项目，bus factor 为一。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性检索：插入顺序/线程/批大小/CPU 变化下逐位一致的 top-k
- INT8 内存 + INT16 mmap 双存储，索引内存约为 FP32 扫描的 1/3.5
- 稠密/稀疏/RRF 混合检索集成于单一依赖，无 HNSW 调参项
- 剪枝规则经零公理 Lean 4 证明，CI 在多架构上做 golden hash 对比

## 适用场景

- 为测试和 CI 提供无需容器的本地向量库
- RAG 或 agent 检索中要求跨重建结果可复现的场景
- 多租户 RAG 中按 cluster_by 做预过滤精确检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: A deterministic embedded vector database. Rust core, Python bindings.
> L22: - **Reproducible agent retrieval:** The same top-k for the same records, across rebuilds, delete/re-insert churn, c
> L23: - **Zero-tuning exact pre-filtered search:** No `M`, `ef_construct`, `hnsw_ef`, or `full_scan_threshold` cliffs to 

## 星数曲线

```mermaid
xychart-beta
    title "mhcurylo/ultrafine 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `db9881f46c4a` · [字段定义](../../DATASET.md)*
