# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**给 NLP 研究与开发者提供模型训练/微调/评测/推理服务的一体化工具包**

基于 PyTorch 的开源语言建模工具包，源自 OpenNMT-py，覆盖 encoder、decoder、encoder-decoder 架构的训练、微调、评测与服务。提供 LoRA、张量并行、BF16 训练、投机解码、FastAPI 推理服务（OpenAI/Anthropic 风格 API）、COMET/BLEU 等评测指标，并支持加载 Hugging Face 系列检查点（Qwen、Gemma、Llama 等）。默认 pip 安装即可完成 CPU 训练与推理，GPU 量化路径需从源码编译扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/微调/评测/推理服务一体化，含 LoRA、张量并行、BF16
- FastAPI 服务支持 OpenAI 风格 Chat/Responses 与 Anthropic Messages API
- 支持 Qwen/Gemma/Mistral/Llama/Whisper/OCR 等 Hugging Face 检查点族
- 原生 COMET/KIWI/XCOMET/MetricX 翻译质量评测与 REINFORCE 训练

## 适用场景

- 训练或微调自己的翻译、对话、OCR 模型
- 通过 OpenAI 风格 API 在本地服务一个大语言模型
- 批量翻译文档并用 COMET 估计翻译质量
- 用 Whisper/Cohere 检查点做语音转录与词级时间戳对齐

## 场景标签

`模型评测` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L179: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-11-27 202 → 2026-12-26 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `75d700be6dfb` · [字段定义](../../DATASET.md)*
