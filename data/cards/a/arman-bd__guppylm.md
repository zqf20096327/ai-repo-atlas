# arman-bd/guppylm

⭐ 4,164 · Python · 推送 2026-12-09 · [GitHub](https://github.com/arman-bd/guppylm) · [官网](https://arman-bd.github.io/guppylm/) · 个人维护

**9M 参数小鱼角色玩具语言模型，教学从零训练全流程**

一个从零训练的 ~8.7M 参数 vanilla transformer 语言模型，以名为 Guppy 的鱼类角色对话为输出形式。项目目的是演示训练语言模型的完整流程：合成数据生成（60K 对话、60 主题）、BPE 分词器、模型架构、训练循环与推理。单 GPU 约 5 分钟可完成训练，提供 Colab 笔记本训练与聊天、浏览器 WebAssembly 本地推理（量化 ONNX ~10MB）、本地 CLI 聊天。限制包括 128 token 上下文、仅单轮对话、无系统提示词。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零完整训练流程：数据生成、BPE 分词器、vanilla transformer、训练循环、推理
- 8.7M 参数，单 GPU 约 5 分钟训练完成
- 浏览器端 WebAssembly 本地推理，无需服务器或 API key
- 60K 合成对话数据集在 HuggingFace 公开

## 适用场景

- 通过一个笔记本完整跑通小型语言模型的训练全流程
- 在浏览器本地运行一个微型语言模型对话演示
- 理解从原始文本到训练权重到生成输出的每个环节

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L18: > **This project exists to show that training your own language model is not magic.**
> L34: It's trained from scratch on 60K synthetic conversations across 60 topics, runs on a single GPU in ~5 minutes, and 
> L70: Runs entirely in your browser via WebAssembly. Downloads a quantized ONNX model (~10 MB) and runs inference locally

## 星数曲线

```mermaid
xychart-beta
    title "arman-bd/guppylm 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4113 --> 4168
    line [4117, 4122, 4138, 4140, 4142, 4143, 4145, 4149, 4151, 4150, 4163, 4162, 4164, 4164]
```

2026-12-10 4,117 → 2027-01-02 4,164（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `685bc3d49e35` · [字段定义](../../DATASET.md)*
