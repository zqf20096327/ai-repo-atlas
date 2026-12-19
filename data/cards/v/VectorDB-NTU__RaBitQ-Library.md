# VectorDB-NTU/RaBitQ-Library

⭐ 304 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/VectorDB-NTU/RaBitQ-Library) · [官网](https://vectordb-ntu.github.io/RaBitQ-Library/) · 组织维护

**为开发者提供 RaBitQ 向量量化与近似最近邻搜索库**

基于研究论文实现的向量量化与近似最近邻搜索库，提供 C++ 与 Python 两种形态。内置三种索引（IVF-RaBitQ、HNSW-RaBitQ、SymphonyQG），支持 L2、内积与余弦三种度量，提供 1–9 bit 量化编码，附带 SIMD 优化的批量打分内核与原生聚类方法；核心量化组件（core/fastscan）可单独链接进自建搜索引擎。Python 通过 PyPI wheel 安装，覆盖多平台，x86-64 依赖 AVX2/FMA。版本 0.10 与 0.9 索引格式不互通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种向量索引，支持 L2/内积/余弦度量与保存加载
- 1–9 bit 量化编码带理论误差界（与 RaBitQ 论文作者共同开发）
- core 与 fastscan 组件可独立链接到自有引擎
- SIMD 内核（AVX2/AVX-512/NEON）与多线程图构建

## 适用场景

- 为嵌入向量构建本地近似最近邻索引并搜索
- 把量化编码组件集成进自研向量搜索引擎
- 按 QPS–recall 权衡选择索引结构做相似度检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8: RaBitQ-Library is a research-backed library for vector quantization and
> L9: approximate nearest-neighbor search. See the research papers.
> L18: - **Use an index or the quantizer.** Build ready-made indexes in Python or C++,

## 星数曲线

```mermaid
xychart-beta
    title "VectorDB-NTU/RaBitQ-Library 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 296 --> 305
    line [297, 298, 297, 298, 299, 300, 303, 304, 304]
```

2026-11-20 297 → 2026-12-19 304（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3f87199dee02` · [字段定义](../../DATASET.md)*
