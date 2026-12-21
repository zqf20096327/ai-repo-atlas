# PaddlePaddle/PaddleFormers

⭐ 12,960 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/PaddlePaddle/PaddleFormers) · 组织维护 · 中文 README

**基于 PaddlePaddle 的大模型训练库，供开发者训练 LLM/VLM**

基于 PaddlePaddle 的 Transformers 库，为 PaddlePaddle 生态提供与 Hugging Face Transformers 对等的模型接口，覆盖 100+ 主流 LLM 与 VLM。核心能力集中在训练侧：预训练与后训练（CPT/SFT/LoRA/DPO），支持张量/流水线/专家并行与 FP8 低精度训练。API 设计与 Hugging Face Transformers 保持一致，输出 Safetensors 权重可供 FastDeploy/vLLM/SGLang 使用。要求 python≥3.12、CUDA≥13.0，GPU 训练依赖 PaddleFleet，另适配昆仑芯 P800、天数天垓150、沐曦 C550 等国产芯片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 100+ 主流 LLM/VLM 的预训练与后训练（CPT/SFT/SFT-LoRA/DPO/DPO-LoRA）
- 支持张量并行、流水线并行、专家并行与 FP8 低精度训练等分布式训练策略
- API 与 Hugging Face Transformers 保持一致，支持 Safetensors 权重格式
- 适配昆仑芯 P800、天数天垓150、沐曦 C550 等国产计算平台

## 适用场景

- 在 PaddlePaddle 生态中对开源大模型进行预训练或 SFT/LoRA/DPO 微调
- 训练支持 Function Call 或 Thinking 能力的模型
- 在国产芯片上完成大模型训练
- 仅安装 tokenizer/processor 快速处理模型输入输出

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: PaddleFormers 是基于百度深度学习框架 PaddlePaddle 搭建的 Transformers 库，旨在为 PaddlePaddle 生态提供与 Hugging Face Transformers 项目对等的模型接口
> L11: 结合业界主流优化方法与飞桨在业务实践中积累的高效特性，PaddleFormers 致力于打造**高性能、低资源占用**的训练体验，帮助用户高效便捷地完成大模型训练，而无需关注底层复杂的优化细节。
> L209: ## 💾安装
> L319: ## 🚀模型训练 & 部署

## 星数曲线

```mermaid
xychart-beta
    title "PaddlePaddle/PaddleFormers 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 12959 --> 12973
    line [12972, 12971, 12970, 12971, 12969, 12966, 12965, 12962, 12963, 12964, 12963, 12964, 12965, 12964, 12963, 12960, 12960]
```

2026-11-22 12,972 → 2026-12-21 12,960（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `63beaca39eac` · [字段定义](../../DATASET.md)*
