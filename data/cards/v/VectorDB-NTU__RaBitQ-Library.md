# VectorDB-NTU/RaBitQ-Library

⭐ 304 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/VectorDB-NTU/RaBitQ-Library) · [官网](https://vectordb-ntu.github.io/RaBitQ-Library/) · 组织维护 · 中文 README

**给向量检索开发者的 RaBitQ 量化与近邻搜索库**

研究论文配套的参考实现库，提供 1–9 位码长的 RaBitQ 向量量化与三种向量索引（IVF-RaBitQ、HNSW-RaBitQ、SymphonyQG），支持 L2、内积与余弦度量。Python 端通过 PyPI 安装预编译 wheel 使用，C++ 端可源码构建或仅链接 core/FastScan 量化组件到自有引擎。SIMD 内核优化构建与查询。限制：量化始终是近似的，即使探测全部簇；0.9 版本无法读取 0.10 创建的新索引格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1–9 位量化码，带理论误差界，与 RaBitQ 作者共同开发
- 三种索引支持 L2/内积/余弦，具有不同 QPS–recall 权衡
- SIMD 优化内核与批量打分（AVX2/AVX-512/NEON）
- core/FastScan 组件可脱离内置索引独立嵌入自有引擎

## 适用场景

- 为嵌入检索场景构建可保存加载的向量索引
- 将量化编码与距离估计集成到自研存储搜索引擎
- 按存储成本与召回需求选择量化位宽与索引结构

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8: RaBitQ-Library is a research-backed library for vector quantization and
> L18: - **Use an index or the quantizer.** Build ready-made indexes in Python or C++,
> L100: Integrate encoding and distance estimation into your own storage and search

## 星数曲线

```mermaid
xychart-beta
    title "VectorDB-NTU/RaBitQ-Library 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 296 --> 305
    line [297, 298, 297, 298, 299, 300, 303, 304, 304]
```

2026-11-18 297 → 2026-12-17 304（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb5d456ae30f` · [字段定义](../../DATASET.md)*
