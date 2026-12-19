# Tencent-Hunyuan/Hy4

⭐ 97 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Tencent-Hunyuan/Hy4) · 组织维护 · 中文 README

**腾讯混元开源的 770B MoE 多模态大模型权重**

腾讯 Hy 团队发布的开源权重模型卡：MoE 架构，总参数 770B、每 token 激活 49B（文本）+1.23B（视觉），支持文本与图像理解，上下文长度 1M，内置 DFly2 投机解码草稿模块与 FP8/GGUF 量化版本。附预训练基准评测表、能力说明（计算机操作、前端与游戏开发、金融办公、科研、个人助理）与已知局限。权重发布在 Hugging Face、ModelScope、AtomGit，部署路径为 vLLM/SGLang 起 OpenAI 兼容 API 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 770B 总参/49B 激活的 MoE 架构，上下文长度 1M tokens
- Gated DSA 稀疏注意力与 DFly2 投机解码（KV cache 共享、常数开销）
- 提供 Instruct、FP8 量化、base 三种权重及 GGUF 压缩版本
- 支持 computer-use、多模态理解与 reasoning_effort 推理模式切换

## 适用场景

- 自建 OpenAI 兼容 API 服务进行长文本与图像理解
- 前端/游戏开发与金融办公类任务的大模型选型评估
- 基于开源权重做量化压缩与推理优化实验

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L19: **Hy4** is a new-generation Mixture-of-Experts (MoE) flagship model developed by the Tencent Hy Team, supporting te
> L159: * We open-source **Hy4**, **Hy4-FP8**, and the pre-trained **Hy4 base** model weights on Hugging Face, ModelScope,
> L173: Deploy Hy4 with vLLM or SGLang first, then call the OpenAI-compatible API:

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy4 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 60 --> 100
    line [63, 71, 73, 76, 83, 84, 87, 88, 89, 90, 91, 93, 95, 96, 97, 97]
```

2026-11-21 63 → 2026-12-19 97（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `91698894017e` · [字段定义](../../DATASET.md)*
