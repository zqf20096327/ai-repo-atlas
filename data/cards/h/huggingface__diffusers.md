# huggingface/diffusers

⭐ 35,177 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/diffusers) · [官网](https://huggingface.co/docs/diffusers) · 组织维护 · 中文 README

**面向开发者的 PyTorch 扩散模型工具箱，生成图像/音频/分子结构**

Hugging Face 维护的 PyTorch 扩散模型库，提供三大核心组件：少量代码即可推理的 diffusion pipelines、可互换的噪声调度器、以及可作为构建块的预训练模型，同时支持推理与自行训练。设计取向为易用性与可定制性。可从 Hub 加载 30,000+ checkpoints，文档覆盖加载、优化与训练指南。支持 pip/conda 安装，提供 Apple Silicon 使用指南，设备可选 cuda/mps/xpu/cpu。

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

- 三大组件：pipelines、可互换噪声调度器、预训练模型构建块
- from_pretrained 加载 Hub 上 30,000+ 预训练 checkpoints
- 同时覆盖推理与训练，文档含优化与训练指南
- 为 AI agent 贡献者提供 .ai/ 项目约定与 skills 机制

## 适用场景

- 几行代码跑通文本生成图像的扩散模型推理
- 组合模型与调度器搭建自定义扩散系统
- 按任务（超分/修复/图生图）查找对应 pipeline 与预训练权重

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: 🤗 Diffusers is the go-to library for state-of-the-art pretrained diffusion models for generating images, audio, and 
> L13: - State-of-the-art diffusion pipelines that can be run in inference with just a few lines of code.
> L15: - Pretrained models that can be used as building blocks, and combined with schedulers, for creating your own end-to

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34944 --> 35198
    line [34965, 34968, 34976, 34985, 34986, 34987, 34988, 34994, 34998, 35006, 35021, 35033, 35048, 35064, 35079, 35085, 35090, 35096, 35103, 35108, 35115, 35121, 35137, 35140, 35147, 35151, 35177]
```

2026-11-24 34,965 → 2026-12-23 35,177（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `724faacfccf5` · [字段定义](../../DATASET.md)*
