# lavinal712/AutoencoderKL

⭐ 93 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lavinal712/AutoencoderKL) · 个人维护

**为研究者提供训练、微调与评测自编码器的 PyTorch Lightning 工具包**

基于 PyTorch Lightning 的自编码器训练工具包，支持训练与微调 Stable Diffusion、FLUX、Qwen-Image、HunyuanImage、Wan、CogVideoX 等使用的图像与视频自编码器，含 VQ-VAE/VQGAN 及 VQ/RVQ/FSQ/LFQ 量化方法。通过 YAML 配置文件定义模型、数据与训练设置，模块化组合编码器、解码器、正则器、损失与指标；集成 Hugging Face Diffusers 加载预训练模型并导出微调结果；用 PSNR/SSIM/LPIPS/rFID/rFVD 评测重建质量，附训练配方指南。面向做扩散模型研究的开发者与科研人员。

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

- 训练/微调 SD、FLUX、Qwen-Image、Wan、CogVideoX 等使用的图像与视频自编码器
- 支持 VQ、RVQ、FSQ、LFQ 量化方法的 VQ-VAE/VQGAN 训练
- YAML 配置驱动的模块化组件组合（编码器/解码器/正则器/损失/指标）
- PSNR、SSIM、LPIPS、rFID、rFVD 重建质量评测与训练指南

## 适用场景

- 为 Stable Diffusion 或 FLUX 训练/微调 VAE
- 实验不同向量量化方法训练 VQGAN
- 多 GPU 从头训练图像自编码器并评测重建质量

## 场景标签

`微调` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: There are many great scripts for training VAE on Github. However, some repositories are no longer actively maintaine
> L13: - Train and fine-tune a variety of image and video autoencoders, including those used in Stable Diffusion, FLUX, Qw
> L37: AutoencoderKL uses YAML configuration files to define models, datasets, and training settings. You can start with o

## 星数曲线

```mermaid
xychart-beta
    title "lavinal712/AutoencoderKL 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-11-26 92 → 2026-12-25 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1440366fdbd1` · [字段定义](../../DATASET.md)*
