# huggingface/diffusers

⭐ 35,185 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/huggingface/diffusers) · [官网](https://huggingface.co/docs/diffusers) · 组织维护 · 中文 README

**给开发者的扩散模型工具箱：图像/音频/分子生成的推理与训练**

面向 PyTorch 的预训练扩散模型库，提供三大组件：少量代码即可推理的 diffusion pipelines、可互换的噪声调度器（不同速度与输出质量）、可作为构建块的预训练模型。同时支持简单推理与自定义训练，强调可用性与可定制性。通过 PyPI/Conda 安装，示例覆盖文本生成图像、自建扩散系统；文档含加载、模块化构建、推理优化与训练指南。README 列出 14 个基于它的项目库，并给出 Apple Silicon 使用指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 7,457 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 安装:pypi 包 `diffusers` 月下载 4,970,946

## 能力要点

- pipelines 几行代码即可完成扩散模型推理
- 可互换噪声调度器与预训练模型构建块，支持自建扩散系统
- Hub 提供 30,000+ 可加载 checkpoint
- 支持推理优化与多任务训练指南

## 适用场景

- 用预训练模型做文本生成图像、图像修复、超分辨率等推理
- 组合模型与调度器搭建自己的扩散系统
- 训练针对不同任务的扩散模型

## 场景标签

`图像生成` `模型训练` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: 🤗 Diffusers is the go-to library for state-of-the-art pretrained diffusion models for generating images, audio, and 
> L13: - State-of-the-art diffusion pipelines that can be run in inference with just a few lines of code.
> L15: - Pretrained models that can be used as building blocks, and combined with schedulers, for creating your own end-to

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 34956 --> 35205
    line [34976, 34985, 34986, 34987, 34988, 34994, 34998, 35006, 35021, 35033, 35048, 35064, 35079, 35085, 35090, 35096, 35103, 35108, 35115, 35121, 35137, 35140, 35147, 35151, 35177, 35181, 35185]
```

2026-11-26 34,976 → 2026-12-25 35,185（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `43e94c664bf3` · [字段定义](../../DATASET.md)*
