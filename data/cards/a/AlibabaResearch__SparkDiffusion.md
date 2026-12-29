# AlibabaResearch/SparkDiffusion

⭐ 544 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AlibabaResearch/SparkDiffusion) · [官网](https://sparkdiffusion.github.io/) · 组织维护 · 中文 README

**视频与流式音视频生成的加速框架，供开发者加速 DiT 推理**

包含两部分：SparkDiffusion 针对 Wan 2.1/2.2 视频 DiT 模型，组合 RoLa 稀疏低秩注意力、CrossDistill 少步蒸馏与自研算子，提供稀疏微调、蒸馏与 T2V/I2V 推理的端到端流程；SparkStreamer 在 MiniMax-H3 33B 基座上做分块自回归的视频+立体声音频流式生成，可作为 vLLM-Omni 插件部署。权重发布于 Hugging Face；运行需 Linux、CUDA GPU、Python 3.10+ 与 Triton/flash-attn；从源码 git clone 安装，无 Docker 方式。H3 适配器遵循 MiniMax H3 Community License 且基座需另行获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RoLa 稀疏注意力 + CrossDistill 少步蒸馏 + 自研算子的联合加速
- 支持 Wan 2.1/2.2 的 T2V 与 I2V，密集/稀疏/蒸馏权重可用同一推理封装对比
- SparkStreamer 分块因果生成带立体声的视频，可从单张 32 GB GPU 起服务
- 可插拔稀疏注意力注册表，自定义注意力变体无需改动核心代码

## 适用场景

- 加速 Wan 2.1/2.2 视频扩散模型的推理生成
- 在消费级 GPU 上分块流式生成带音频的长视频
- 对视频 DiT 模型做稀疏微调与少步蒸馏训练
- 通过 ComfyUI 节点在图形工作流中调用推理

## 场景标签

`视频生成` `多模态` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L21: **SparkDiffusion** is a video-generation acceleration framework for Diffusion
> L25: The framework targets the Wan 2.1 and Wan 2.2 video diffusion models and provides
> L92:  exactly at inference, and a vLLM-Omni serving path from one 32 GB GPU (with the released packed

## 星数曲线

```mermaid
xychart-beta
    title "AlibabaResearch/SparkDiffusion 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 367 --> 560
    line [383, 449, 464, 489, 510, 525, 544, 544]
```

2026-12-21 383 → 2026-12-29 544（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d09e6535bc64` · [字段定义](../../DATASET.md)*
