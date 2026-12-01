# NGT-labs/NGT

⭐ 1,376 · C++ · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/NGT-labs/NGT) · 组织维护

**面向开发者的高维向量近似最近邻检索库与工具**

NGT 提供命令行工具与库，对高维向量空间（数十至数千维）的大规模数据执行近似最近邻搜索。包含三种方法：图与树混合的 NGT、量化图 QG、量化 Blob 图 QBG（可处理十亿级对象）。支持 L1/L2/Cosine/Angular/Hamming/Jaccard/内积等距离函数，对象可动态增删，提供共享内存选项以处理超出内存规模的索引，绑定 Python/Ruby/PHP/Rust/Go/C/C++ 等语言。QG 与 QBG 依赖 BLAS/LAPACK；Windows 构建仅支持 MinGW-w64，不支持 MSVC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 NGT/QG/QBG 三种索引方法，QBG 可处理十亿级对象
- 支持 9 种距离函数与 FP16/量化数据类型
- 共享内存（内存映射文件）选项支持超内存规模索引
- 绑定 Python/Ruby/PHP/Rust/Go/C/C++，并作为 LlamaIndex 向量存储提供

## 适用场景

- 为图像检索或嵌入向量搜索构建 ANN 索引
- 需要动态增删向量对象的检索服务
- 超出内存规模的大规模向量索引（共享内存/量化方案）

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **NGT** provides commands and a library for performing high-speed approximate nearest neighbor searches against a la
> L118: - Supported distance functions: L1, L2, Cosine similarity, Angular, Hamming, Jaccard, Poincare, Lorentz, and Inner
> L120: - Supported languages: Python, Ruby, PHP, Rust, Go, C, and C++

## 星数曲线

```mermaid
xychart-beta
    title "NGT-labs/NGT 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 1374 --> 1378
    line [1375, 1376, 1377, 1375, 1376, 1376]
```

2026-10-29 1,375 → 2026-12-01 1,376（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0861e64798da` · [字段定义](../../DATASET.md)*
