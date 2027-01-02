# AlibabaResearch/SparkDiffusion

⭐ 616 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AlibabaResearch/SparkDiffusion) · [官网](https://sparkdiffusion.github.io/) · 组织维护 · 中文 README

**视频与流式音视频生成加速框架，含训练蒸馏与推理算子**

面向 DiT 视频生成模型的加速框架，组合 RoLa 稀疏低秩注意力、CrossDistill 少步蒸馏与自研算子，针对 Wan 2.1/2.2 提供 T2V/I2V 的稀疏微调、蒸馏与推理完整流程，并发布加速后的 Hugging Face 权重。sparkstreamer/ 部分将同类方法扩展到 MiniMax-H3 33B 基座的块因果音视频流式生成，经 vLLM-Omni 插件服务化。运行需 Linux、CUDA GPU、Python 3.10+、Triton 与 flash-attn；训练需外部 SLA 检出。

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

- RoLa 稀疏低秩注意力同时用于训练与推理
- CrossDistill 少步蒸馏与自研无依赖推理算子（sparkdiffusion/ops/）
- 支持 Wan 2.1/2.2 的 T2V/I2V，密集/稀疏/蒸馏权重经同一推理封装比较
- SparkStreamer 经 vLLM-Omni 插件提供流式音视频解码与 KV offload

## 适用场景

- 加速 Wan 2.1/2.2 视频生成的推理与部署
- 对视频扩散模型做稀疏注意力微调与少步蒸馏
- 在消费级 GPU 上运行流式音视频生成（RTX 5090）
- 通过 ComfyUI 节点在图形工作流中调用推理

## 场景标签

`视频生成` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L22: **SparkDiffusion** is a video-generation acceleration framework for Diffusion
> L26: The framework targets the Wan 2.1 and Wan 2.2 video diffusion models and provides
> L32: **SparkStreamer** (`sparkstreamer/`) extends the same ideas to

## 星数曲线

```mermaid
xychart-beta
    title "AlibabaResearch/SparkDiffusion 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 361 --> 627
    line [383, 449, 464, 489, 510, 525, 544, 582, 594, 605, 605]
```

2026-12-21 383 → 2027-01-02 605（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `970ac5ac1622` · [字段定义](../../DATASET.md)*
