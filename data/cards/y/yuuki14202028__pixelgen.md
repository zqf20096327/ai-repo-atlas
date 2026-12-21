# yuuki14202028/pixelgen

⭐ 10 · Python · NOASSERTION · 推送 2026-08-23 · [GitHub](https://github.com/yuuki14202028/pixelgen) · [官网](https://huggingface.co/spaces/yuuki14202028/minecraft-item-16px-demo) · 个人维护

**从文本提示生成真实 16×16 Minecraft 模组物品贴图的微调模型与工具链**

仓库包含 minecraft-item-16px 模型的训练与工具脚本：对 Stable Diffusion 1.5 微调，使模型在 256px 画布上按最近邻放大的 16×16 块状网格作画，块平均折叠无损恢复为 16×16 RGBA 贴图，透明度以品红色承载并事后抠出。提供数据准备、训练（VAE 与 CLIP 冻结，仅训 UNet）、采样折叠、img2img 草图补全、材质套件变体等脚本，训练数据为 Modrinth 模组贴图数据集，模型权重以 OpenRAIL-M 许可发布。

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

- Stable Diffusion 1.5 微调，直接输出可放入资源包的 16×16 RGBA 贴图
- 无损折叠机制：256px 输出经块平均精确恢复 16×16 像素
- sketch2tex.py 支持手绘 16×16 草图经 img2img 补全为成品贴图
- 提供浏览器 Gradio demo，无需安装与 GPU

## 适用场景

- 为 Minecraft 模组或资源包批量生成物品贴图
- 从手绘草图补全生成成品物品贴图
- 基于一个设计生成整套材质等级变体

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: — a Stable Diffusion 1.5 fine-tune that generates real 16×16 Minecraft mod item textures with
> L55: |`train.py`|full UNet fine-tune, VAE latents cached, min-SNR weighting, resumable|
> L62: |`space/app.py`|the Gradio demo on the Hub — text, sketch and tier-set tabs|

## 星数曲线

```mermaid
xychart-beta
    title "yuuki14202028/pixelgen 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e2378c6bbe4` · [字段定义](../../DATASET.md)*
