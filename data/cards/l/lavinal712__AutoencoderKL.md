# lavinal712/AutoencoderKL

⭐ 93 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/lavinal712/AutoencoderKL) · 个人维护

**面向研究者的 AutoencoderKL（VAE）训练与评测工具包**

基于 PyTorch Lightning 的训练脚本集合，用于训练和微调 Stable Diffusion VAE 与 FLUX VAE，并支持 VQ-VAE、VQGAN 等量化模型（VQ/RVQ/FSQ/LFQ）。评测环节用 torchmetrics 计算 rFID、PSNR、SSIM、LPIPS 等重建指标，提供多 GPU 评测脚本、ImageNet 默认数据集及 HuggingFace 权重加载。训练通过 configs 目录中的配置文件驱动，README 附学习率、判别器启用时机等训练建议。面向需要自行修改与扩展代码的研究场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Stable Diffusion VAE 与 FLUX VAE 的训练与微调
- 支持 VQ/RVQ/FSQ/LFQ 四种量化的 VQ-VAE 与 VQGAN 训练
- rFID/PSNR/SSIM/LPIPS 重建质量评测，含多 GPU 评测脚本
- 提供 ImageNet 上的基准评测结果表

## 适用场景

- 为自己的数据集训练或微调 Stable Diffusion 的 VAE
- 训练 VQ-VAE/VQGAN 等量化自编码器模型
- 对多个 VAE 权重在 ImageNet 上做重建质量基准评测
- 将训练好的 Lightning 模型转换为 diffusers 格式

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L9: There are many great training scripts for VAE on Github. However, some repositories are not maintained and some are 
> L11: - Support training and finetuning both Stable Diffusion VAE and FLUX VAE.
> L13: - Support evaluating reconstruction quality with rFID, PSNR, SSIM, and LPIPS.

## 星数曲线

```mermaid
xychart-beta
    title "lavinal712/AutoencoderKL 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-03", "2026-12-12"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-11-13 92 → 2026-12-12 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7778eabbc0ee` · [字段定义](../../DATASET.md)*
