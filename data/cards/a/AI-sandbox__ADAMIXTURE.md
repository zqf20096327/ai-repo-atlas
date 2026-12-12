# AI-sandbox/ADAMIXTURE

⭐ 47 · Python · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/AI-sandbox/ADAMIXTURE) · [官网](https://ai-sandbox.github.io/adamixture-showcase/) · 组织维护

**为生物银行级基因数据做快速群体遗传聚类推断的工具**

ADAMIXTURE 是 ADMIXTURE 的 CPU/GPU 快速实现，面向生物银行规模的遗传聚类，输出与 ADMIXTURE 兼容的 .P/.Q 文件并自动生成 PNG 可视化。支持 BED/VCF/PGEN/BCF 输入、多线程、多 K 扫描、交叉验证、投影模式（固定 P 估计新样本 Q）、监督模式（部分样本带标签）以及跨运行聚类对齐绘图。通过 PyPI、Bioconda 或 Docker（仅 CPU）分发；GPU 加速需 CUDA 或 Apple Silicon MPS，Docker 镜像仅支持 CPU 推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出 .P/.Q 文件与 ADMIXTURE 兼容，并生成祖先比例 PNG 图
- 支持 NVIDIA CUDA 与 Apple Silicon MPS 两种 GPU 加速路径
- 支持多 K 扫描、交叉验证、投影模式与监督模式
- 提供 adamixture-project/supervised/plot/eval/stability 等 CLI

## 适用场景

- 对生物银行规模的基因型数据推断群体祖先成分
- 用交叉验证估计最优 K 值
- 用已训练的 P 矩阵对新样本做祖先比例投影
- 用部分已知群体标签做监督式聚类

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: **ADAMIXTURE** is a fast CPU/GPU implementation of ADMIXTURE for biobank-scale genetic clustering. `.P` and `.Q` ou
> L60: To train a model, simply invoke the following commands from the root directory of the project. For more info about 

## 星数曲线

```mermaid
xychart-beta
    title "AI-sandbox/ADAMIXTURE 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 37 --> 48
    line [38, 40, 43, 44, 45, 46, 47, 47]
```

2026-11-13 38 → 2026-12-12 47（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28e2dda15fd7` · [字段定义](../../DATASET.md)*
