# oguzeldereli/ttf-ternary

⭐ 53 · Python · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/oguzeldereli/ttf-ternary) · 个人维护

**TTF 训练器：低显存训练/转换三元 LLM，权重无需主权重**

实现 two-timescale threshold flips（TTF）方法的训练器：权重全程以 1.6 比特（每字节 5 trits）打包，优化器状态为低秩形式（约每权重 1 字节），替代 12-16 字节的主权重加 Adam 状态。支持从零训练、从三元 checkpoint 续训、Qwen3.5/3.8 与 Llama 风格架构、BitNet b1.58 与全精度基线对比及评测；配套 ttf-conversion 转换预训练模型、ttf-home 提供带 ggml 运行时的一体化工具。README 附论文 LaTeX 源码，报告 110M 至 27B 规模的验证损失与显存数据。训练仅支持 Linux + NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重打包 1.6 比特、优化器状态约 1 字节/权重，23B 模型可在 16 GB 显存上训练
- 支持从零训练与转换后恢复训练（配合 ttf-conversion 蒸馏）
- 导出 .ttf（GGUF 容器）或标准 GGUF，供 llama.cpp 运行时推理
- 支持 TTF 与 BitNet b1.58、全精度基线在同一数据与调度下对比评测

## 适用场景

- 在单张消费级 GPU 上训练或微调大参数量三元语言模型
- 将 Hugging Face 预训练模型转换为三元格式并做恢复训练
- 对比三元训练方法与 BitNet b1.58 基线的验证损失
- 导出 GGUF 在本地运行、对话和部署训练好的模型

## 场景标签

`模型训练` `微调` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Train ternary ({-1, 0, +1}) language models **without full-precision master weights**. The weights stay packed at 1.
> L22: |**ttf-ternary** (this one)|the trainer: TTF from scratch or from a ternary checkpoint, Llama-style models and Qwen
> L36: - Linux with an NVIDIA GPU (CUDA). The kernels are Triton and use the int8 tensor cores; measured on RTX 3090 Ti,

## 星数曲线

```mermaid
xychart-beta
    title "oguzeldereli/ttf-ternary 星数(近 14 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 22 --> 55
    line [24, 32, 41, 43, 44, 45, 46, 47, 48, 50, 51, 52, 53, 53]
```

2026-11-10 24 → 2026-12-04 53（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d5c083f79c1a` · [字段定义](../../DATASET.md)*
