# AI-sandbox/ADAMIXTURE

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-02 · [GitHub](https://github.com/AI-sandbox/ADAMIXTURE) · [官网](https://ai-sandbox.github.io/adamixture-showcase/) · 组织维护

**生物银行规模群体遗传聚类的快速 ADMIXTURE 实现**

ADMIXTURE 遗传聚类算法的 CPU/GPU 重新实现，输出与原版 ADMIXTURE 兼容的 .P/.Q 文件，发表于 Bioinformatics。支持 PLINK BED/PGEN 与 VCF/BCF 输入，提供多线程、CUDA/MPS GPU 加速、多 K 扫描、交叉验证、新样本投影、有监督模式与自动聚类对齐可视化。以 PyPI 包（预编译 wheel）与多架构 Docker 镜像分发，默认求解器为 BR-QN，保留 Adam-EM 供复现。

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

- .P/.Q 输出与 ADMIXTURE 兼容
- 支持 NVIDIA CUDA 与 Apple Silicon MPS GPU 加速
- 支持 BED/VCF/PGEN/BCF 多格式输入与多 K 扫描、交叉验证
- 自动生成 300 DPI 祖源比例可视化图并跨运行对齐聚类

## 适用场景

- 对生物银行规模基因型数据做群体结构聚类
- 用训练好的 P 矩阵对新样本估计祖源比例
- 用已知群体标签做有监督祖源推断
- 用交叉验证估计最优 K 值

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **ADAMIXTURE** is a fast CPU/GPU implementation of ADMIXTURE for biobank-scale genetic clustering. `.P` and `.Q` ou
> L17: ADAMIXTURE runs cross-platform on **Linux**, **macOS**, and **Windows**, supporting CPU computation as well as GPU 
> L55: To train a model, simply invoke the following commands from the root directory of the project. For more info about 

## 星数曲线

```mermaid
xychart-beta
    title "AI-sandbox/ADAMIXTURE 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 36 --> 47
    line [37, 38, 40, 43, 44, 45, 46]
```

2026-11-06 37 → 2026-12-06 46（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8e71c92cb367` · [字段定义](../../DATASET.md)*
