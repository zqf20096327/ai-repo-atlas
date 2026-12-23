# AlibabaResearch/SparkDiffusion

⭐ 449 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/AlibabaResearch/SparkDiffusion) · [官网](https://sparkdiffusion.github.io/) · 组织维护 · 中文 README

**给视频扩散模型做推理加速并支持流式音视频生成的框架**

面向 Diffusion Transformer 视频模型的加速框架，组合稀疏低秩注意力（RoLa）、少步蒸馏（CrossDistill）与自研高性能算子，针对 Wan 2.1/2.2 提供 T2V/I2V 的稀疏微调、蒸馏与推理端到端流程。附带的 SparkStreamer 将 MiniMax-H3 33B 基座改造为逐块生成的流式音视频模型（视频+立体声），以 vLLM-Omni 插件形式提供推理服务，权重以 LoRA/RoLA 适配器发布在 Hugging Face，需自行获取并转换基座模型。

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

- 稀疏注意力+少步蒸馏+自研算子的联合加速，提供 T2V/I2V 推理封装
- SparkStreamer 逐块生成带立体声的长视频，可经 vLLM-Omni 提供流式服务
- 可插拔的稀疏注意力注册表，自定义注意力变体无需改动核心代码
- 提供多个稀疏/蒸馏检查点（480P/720P、0.90–0.97 稀疏度、3/4 步）

## 适用场景

- 在消费级或数据中心 GPU 上加速 Wan 2.1/2.2 文生视频/图生视频推理
- 对扩散模型做稀疏微调与少步蒸馏训练
- 逐块流式生成带立体声的长时视频
- 通过 ComfyUI 节点在工作流中调用其推理入口

## 场景标签

`视频生成` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L21: **SparkDiffusion** is a video-generation acceleration framework for Diffusion
> L122: - Linux with a CUDA-capable GPU
> L207:  or with `git clone` into `ComfyUI/custom_nodes`.

## 星数曲线

```mermaid
xychart-beta
    title "AlibabaResearch/SparkDiffusion 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 377 --> 455
    line [383, 449]
```

2026-12-21 383 → 2026-12-23 449（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a3e47c7fa618` · [字段定义](../../DATASET.md)*
