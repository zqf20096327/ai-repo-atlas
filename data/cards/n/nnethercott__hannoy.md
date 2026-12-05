# nnethercott/hannoy

⭐ 89 · Rust · MIT · 推送 2026-11-12 · [GitHub](https://github.com/nnethercott/hannoy) · [官网](https://docs.rs/hannoy) · 个人维护

**Rust 的 LMDB 键值后端 HNSW 向量索引库**

基于 arroy 实现的键值后端 HNSW 库，使用内存映射 KV 存储 LMDB 作存储后端，将向量索引写入磁盘，适用于数据集超出内存或多程序共享机器的场景。支持欧氏、余弦、曼哈顿、汉明距离及其量化版本，提供 Rust API 与 maturin/pyo3 Python 绑定，rayon 多线程构建，支持不重建全索引的动态插入删除。构建时需 Rust 工具链，README 未提及 GPU 加速（列为缺失特性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LMDB 磁盘后端索引超内存规模的数据集
- 4 种距离度量及量化版本
- Python 绑定（maturin/pyo3）与 numpy 批量导入
- 动态插入/删除无需全量重建，非阻塞并发读

## 适用场景

- 向量数据超出内存时做近邻检索
- 多线程环境下查询向量索引
- Python/Rust 应用中嵌入向量索引功能

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L10: hannoy is a key-value backed HNSW implementation based on arroy.
> L16: - Supported metrics: euclidean, cosine, manhattan, hamming, as well as quantized counterparts.

## 星数曲线

```mermaid
xychart-beta
    title "nnethercott/hannoy 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-14", "2026-12-05"]
    y-axis "stars" 87 --> 90
    line [88, 89, 89]
```

2026-11-02 88 → 2026-12-05 89（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d3aee97f955d` · [字段定义](../../DATASET.md)*
