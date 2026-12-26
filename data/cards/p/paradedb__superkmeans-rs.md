# paradedb/superkmeans-rs

⭐ 18 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/paradedb/superkmeans-rs) · [官网](https://crates.io/crates/superkmeans-rs) · 组织维护

**面向高维向量嵌入的 Rust k-means 聚类库**

CWI SuperKMeans 论文的 Rust 实现，对高维向量嵌入做 k-means 聚类，采用 ADSampling 风格的距离剪枝。默认在调用线程上运行训练与分配，可选 Rayon 线程池并行，三种并行模式（Sequential/Threads/Pool）下结果一致。默认后端为纯 Rust（matrixmultiply），可通过 Cargo feature 切换到系统 OpenBLAS 或 macOS Accelerate。以 crate 形式发布，附 API 文档与示例。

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

- ADSampling 风格距离剪枝的高维 k-means 聚类
- 三种并行模式（调用线程/专属线程池/共享池），各模式结果一致
- 默认纯 Rust 后端无需系统 BLAS，可选 OpenBLAS/Accelerate
- 分层聚类 HierarchicalSuperKMeans 支持流式初始划分

## 适用场景

- 对高维向量嵌入做 k-means 聚类
- 多线程/共享线程池环境下的批量聚类计算
- 为向量检索构建分层聚类索引结构

## 场景标签

 · 领域:机器学习/向量聚类

## 证据(README 行号)

> L9: A Rust port of SuperKMeans for k-means clustering of high-dimensional vector
> L10: embeddings, with ADSampling-style

## 星数曲线

```mermaid
xychart-beta
    title "paradedb/superkmeans-rs 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-27 16 → 2026-12-26 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c83303754a66` · [字段定义](../../DATASET.md)*
