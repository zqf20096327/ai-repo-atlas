# Haruko386/ApDepth

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Haruko386/ApDepth) · [官网](https://haruko386.github.io/research/) · 个人维护

**基于扩散模型的单目深度估计研究与推理代码库**

ApDepth 是一个单目深度估计模型实现，将冻结的 Depth Anything V2 先验与微调的扩散 U-Net 结合，以确定性单步方式生成深度图，不进行迭代去重采样。仓库基于 Marigold 构建，提供 Stage 2 训练、推理与评测代码：git clone 后通过 conda 或 Docker 部署，支持 fp16、分辨率/集成次数等推理参数与 Apple Silicon MPS，评测需下载 NYU 等数据集，训练提供 SDWT+FFT 等三种配方及配置文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结 Depth Anything V2 先验 + 微调扩散 U-Net 的单步确定性深度估计
- 提供 Docker 环境（预装 PyTorch/CUDA）与 conda 两种部署方式
- 支持 fp16、ensemble_size、processing_res 等推理参数与 MPS 加速
- 保留三种训练配方（SDWT+FFT / SDWT / legacy FFT）与消融配置

## 适用场景

- 对单张图像生成深度图
- 在 NYU 等基准数据集上运行评测脚本复现论文结果
- 基于 SD2.1 与 DA2 先验开展深度估计训练实验

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L13: We present **ApDepth**, a deterministic, single-step
> L110: ## 🖼️ Inference on images
> L149: ## 🔬 Evaluation

## 星数曲线

```mermaid
xychart-beta
    title "Haruko386/ApDepth 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa851d7e2ecc` · [字段定义](../../DATASET.md)*
