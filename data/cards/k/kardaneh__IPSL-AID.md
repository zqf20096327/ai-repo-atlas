# kardaneh/IPSL-AID

⭐ 16 · Jupyter Notebook · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/kardaneh/IPSL-AID) · [官网](https://kardaneh.github.io/IPSL-AID/index.html) · 组织维护

**科研用扩散模型气候降尺度框架，面向 GPU 集群**

面向气候研究者的降尺度框架：基于扩散模型，将粗分辨率气候场（如全球模式输出）重建为高分辨率场，目标复现 ERA5 等参考数据集的细尺度空间变率。支持两步流程：先以 AID-BC（分位数映射或最优传输）做偏差校正，再分块生成细尺度结构并拼装为全球场。为大规模分布式训练与推理设计，覆盖全球/区域域与长时间序列，适用于 CMIP7 等气候预估。CNRS 于 2025 年开发，提供 readthedocs 文档与 BibTeX 引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩散模型驱动的气候数据降尺度（如近地表温度、风分量、降水）
- AID-BC 偏差校正支持分位数映射或最优传输
- 分块生成并拼装全球场，支持分布式训练与推理
- 支持全球与区域域及长时间序列

## 适用场景

- 把粗分辨率全球气候模式输出降尺度到区域高分辨率
- 对气候模式预估（如 CMIP7）做偏差校正后生成细尺度结构
- 在 GPU 集群/HPC 上训练和推理降尺度模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: **IPSL-AID** is a high-performance research framework for **climate data downscaling** based on **diffusion models*

## 星数曲线

```mermaid
xychart-beta
    title "kardaneh/IPSL-AID 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `53f52942ab19` · [字段定义](../../DATASET.md)*
