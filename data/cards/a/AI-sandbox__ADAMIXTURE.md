# AI-sandbox/ADAMIXTURE

⭐ 47 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/AI-sandbox/ADAMIXTURE) · [官网](https://ai-sandbox.github.io/adamixture-showcase/) · 组织维护

**给生物银行做大规模遗传群体聚类（ADMIXTURE 兼容）的工具**

ADAMIXTURE 是 ADMIXTURE 方法的 CPU/GPU 快速实现，用于生物银行规模的遗传聚类，.P/.Q 输出与 ADMIXTURE 兼容，方法发表于 Bioinformatics。支持 PLINK BED/PGEN、VCF、BCF 输入，提供多 K 扫描、交叉验证、聚类对齐绘图、投影模式与监督模式，附带 adamixture-project/supervised/plot/eval/stability 等 CLI。安装方式包括 PyPI wheel、`[gpu]` extra、Bioconda 与 Docker 镜像（Docker 仅支持 CPU）。GPU 路径依赖 CUDA 或 Apple MPS，并需 PyTorch 与 Ninja；生物银行规模数据集内存需求高。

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

- CPU/GPU 实现，输出 .P/.Q 与 ADMIXTURE 兼容
- 支持 BED/PGEN/VCF/BCF 输入与多线程、多 K 扫描
- 交叉验证估计最优 K，投影与监督两种推断模式
- 提供 PyPI、Bioconda、Docker 多架构镜像安装

## 适用场景

- 对生物银行规模基因型数据做群体结构聚类
- 用交叉验证扫描 K 值选择最优群体数
- 用预训练 P 矩阵对新样本做祖先比例投影
- 基于已知标签做监督式群体划分

## 场景标签

 · 领域:群体遗传学/生物信息学

## 证据(README 行号)

> L11: **ADAMIXTURE** is a fast CPU/GPU implementation of ADMIXTURE for biobank-scale genetic clustering. `.P` and `.Q` ou
> L60: To train a model, simply invoke the following commands from the root directory of the project. For more info about 

## 星数曲线

```mermaid
xychart-beta
    title "AI-sandbox/ADAMIXTURE 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18"]
    y-axis "stars" 37 --> 48
    line [38, 40, 43, 44, 45, 46, 47, 47]
```

2026-11-19 38 → 2026-12-18 47（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8c32fa8c38de` · [字段定义](../../DATASET.md)*
