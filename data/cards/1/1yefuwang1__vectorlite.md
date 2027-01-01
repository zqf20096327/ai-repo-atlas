# 1yefuwang1/vectorlite

⭐ 362 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/1yefuwang1/vectorlite) · [官网](https://1yefuwang1.github.io/vectorlite/) · 个人维护

**SQLite 可加载扩展：用 SQL 接口做进程内向量搜索**

Vectorlite 是一个 SQLite 运行时可加载扩展，基于 hnswlib 提供近似最近邻搜索，任何带 SQLite 驱动的语言均可通过 SQL 接口调用。主实现为 Rust，保留 hnswlib 与 Google Highway 的原生 C++ SIMD 部分；支持 l2/cosine/内积距离、HNSW 参数调优、rowid 元数据过滤（需 SQLite ≥3.38）、索引持久化与 JSON 向量序列化。另有实验性的 SQLite-backed DiskANN 模式。当前处于 beta，可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 hnswlib 的 ANN 搜索，通过 SQL 虚拟表与标量函数提供
- Highway SIMD 加速的向量距离实现，支持 l2/cosine/ip 距离
- 索引可保存/加载（含 hnswlib 旧格式兼容），向量支持 JSON 序列化
- 提供 Python wheel 与 npm 包，覆盖 Linux x64/aarch64、Windows x64、macOS arm64

## 适用场景

- 在已有 SQLite 应用中加入向量检索能力
- 为多语言项目提供进程内向量搜索
- 用 SQL 完成 kNN 查询与向量元数据过滤
- 将 hnswlib 索引持久化并在 SQLite 中复用

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: Vectorlite is a Runtime-loadable extension for SQLite that enables fast vector search based on hnswlib and works on 
> L37: 1. Fast ANN(approximate nearest neighbors) search backed by hnswlib. Vector query is significantly faster than simi

## 星数曲线

```mermaid
xychart-beta
    title "1yefuwang1/vectorlite 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-24", "2027-01-01"]
    y-axis "stars" 359 --> 363
    line [360, 361, 362, 362]
```

2026-12-02 360 → 2027-01-01 362（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7de915c07f42` · [字段定义](../../DATASET.md)*
