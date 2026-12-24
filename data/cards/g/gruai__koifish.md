# gruai/koifish

⭐ 29 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/gruai/koifish) · 个人维护 · 中文 README

**单卡 4090 上微调与推理大模型的 C++ 轻量框架**

以 C++/CUDA 实现的 LLM 训练与推理框架，覆盖预训练（CPT）、SFT、DPO 与推理，支持掩码扩散语言模型与 AR 模型、16/8/4/2/1 位混合精度训练及专家进化优化。README 给出在单张 4090 上训练 4~32B 模型微调与 GPT2 系列预训练的耗时、显存与吞吐数据。推理模块 CPU 版无第三方库依赖；训练模块需要 FP8 GPU、cudnn 与 CUDA Toolkit 12.5+。面向希望在消费级单卡上训练/推理模型的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MDLM 扩散语言模型与 AR 模型两类架构
- 16/8/4/2/1 位混合精度训练与量化推理
- 单张 4090 上微调 4~32B 模型、推理 Qwen3-32B
- 自包含 C++/CUDA 工程，CPU 推理无第三方依赖

## 适用场景

- 在单张消费级显卡上微调 Qwen3 等开源模型
- 低显存条件下本地推理 32B 级别模型
- 复现 GPT2 规模模型的预训练实验

## 场景标签

`微调` `模型训练` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Sparse & quantized LLM training/inference/CPT/SFT/DPO.
> L5: Koifish is a lightweight & powerfule framework in C++/cu, which needs much less resource than other.
> L27: - Self-contained C++/cu project with minimal dependencies

## 星数曲线

```mermaid
xychart-beta
    title "gruai/koifish 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-25 29 → 2026-12-24 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7c997785cb59` · [字段定义](../../DATASET.md)*
