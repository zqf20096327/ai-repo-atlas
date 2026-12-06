# lavinal712/AutoencoderKL

⭐ 93 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lavinal712/AutoencoderKL) · 个人维护

**研究者训练/微调/评测 AutoencoderKL VAE 的 Lightning 工具包**

面向扩散模型研究者的 VAE 训练工具包：基于 PyTorch Lightning，支持 Stable Diffusion 与 FLUX 的 VAE 训练与微调，支持 VQ-VAE/VQGAN 四种量化方式（VQ/RVQ/FSQ/LFQ），用 rFID、PSNR、SSIM、LPIPS 评测重建质量，并通过 torchmetrics 在验证/测试时聚合指标。提供多 GPU 训练与多线程评测脚本，可通过 use_hf 加载 Hugging Face 权重，附训练配方（学习率、判别器、感知损失），并说明用 diffusers 官方脚本将 Lightning 模型转为 diffusers 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SD VAE 与 FLUX VAE 的训练与微调（指定 ckpt_path 与 trainable_ae_params）
- 支持 VQ-VAE/VQGAN 的 VQ、RVQ、FSQ、LFQ 四种量化方式
- 重建质量评测：rFID、PSNR、SSIM、LPIPS，torchmetrics 在线聚合
- 提供 ImageNet 基线评测表与 VAE 训练经验指引

## 适用场景

- 训练自定义架构的 VAE 用于扩散模型研究
- 在自有数据集上微调 SD/FLUX 的 VAE 并保持潜空间
- 用 rFID/PSNR/SSIM/LPIPS 基准对比不同 VAE 权重
- 将训练好的 Lightning VAE 转为 diffusers 格式使用

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L9: There are many great training scripts for VAE on Github. However, some repositories are not maintained and some are 
> L11: - Support training and finetuning both Stable Diffusion VAE and FLUX VAE.
> L13: - Support evaluating reconstruction quality with rFID, PSNR, SSIM, and LPIPS.

## 星数曲线

```mermaid
xychart-beta
    title "lavinal712/AutoencoderKL 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-12-03", "2026-12-06"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-11-06 92 → 2026-12-06 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `336a8cc33e54` · [字段定义](../../DATASET.md)*
