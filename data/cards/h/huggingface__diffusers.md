# huggingface/diffusers

⭐ 35,108 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/diffusers) · [官网](https://huggingface.co/docs/diffusers) · 组织维护

**PyTorch 扩散模型工具库：几行代码完成图像/音频生成与训练**

面向 PyTorch 生态的预训练扩散模型库，提供三大组件：可少量代码运行推理的 diffusion pipelines、可互换的噪声调度器、可组合搭建自定义扩散系统的预训练模型模块。定位为兼顾推理与训练的模块化工具箱，设计上偏重可用性与可定制性。支持从 Hub 加载 30,000+ checkpoint，文档覆盖推理优化与多种训练技术，另为 AI agent 贡献者提供项目约定插件。安装走 PyPI 或 conda，Apple Silicon 有专门指南。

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

- 提供图像、音频及分子 3D 结构生成的扩散模型 pipelines
- 可互换噪声调度器，调节扩散速度与输出质量
- 预训练模型可作为模块组合构建端到端扩散系统
- 为 AI agent 提供项目约定插件（claude plugin / diffusers-cli skills）

## 适用场景

- 几行代码加载预训练模型生成文本到图像
- 训练自己的扩散模型（文生图、图像修复、超分辨率等任务）
- 组合模型与调度器搭建自定义扩散系统
- 对扩散模型做推理加速与内存优化

## 场景标签

`图像生成` `视频生成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L7: 🤗 Diffusers is the go-to library for state-of-the-art pretrained diffusion models for generating images, audio, and 
> L13: - State-of-the-art diffusion pipelines that can be run in inference with just a few lines of code.
> L15: - Pretrained models that can be used as building blocks, and combined with schedulers, for creating your own end-to

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/diffusers 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 34907 --> 35126
    line [34925, 34934, 34941, 34954, 34959, 34960, 34965, 34968, 34976, 34985, 34986, 34987, 34988, 34994, 34998, 35006, 35021, 35033, 35048, 35064, 35079, 35085, 35090, 35096, 35103, 35108]
```

2026-11-17 34,925 → 2026-12-16 35,108（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `808633f8c568` · [字段定义](../../DATASET.md)*
