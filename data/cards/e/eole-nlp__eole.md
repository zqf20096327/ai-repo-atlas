# eole-nlp/eole

⭐ 202 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包：训练/微调/评测/服务**

从 OpenNMT-py 衍生的语言建模工具包，基于 PyTorch 提供训练、微调、评测与服务，覆盖编码器、解码器及编码器-解码器架构，用于语言生成、机器翻译、翻译质量评分、视觉与 OCR、语音识别等任务。可直接加载受支持的 Hugging Face 检查点或训练自有架构；提供 CLI 推理、FastAPI 服务端（OpenAI/Anthropic 风格 API）、本地浏览器工作台（Chat/Translate/OCR/RAG），支持 LoRA、量化、投机解码与 MTP。默认 pip 安装为纯 CPU 可用，量化路径需从源码编译 CUDA 扩展或使用 Docker/预编译 CUDA wheel。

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

- 训练/微调/评测/服务一体，支持 Transformer、RNN、LoRA、量化与张量并行
- FastAPI 服务端提供 OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages API
- 原生 COMET/XCOMET/MetricX 翻译质量评分与 REINFORCE 强化学习训练
- 支持 Qwen/Gemma/Mistral/Llama/Whisper/DeepSeek-OCR 等 Hugging Face 模型家族

## 适用场景

- 训练或微调自己的翻译/语言模型（含 CPU 教程与 Qwen LoRA 流程）
- 本地部署聊天/翻译/OCR/RAG 工作台并托管 OpenAI 风格 API
- 用 COMET/XCOMET 等评分器估计翻译质量
- 在浏览器中试用或评估模型并监控 GPU 基准

## 场景标签

`微调` `模型评测` `模型训练` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L155: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,
> L145: - **Training and fine-tuning:** Transformer encoder, decoder, and encoder-decoder

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 201 --> 203
    line [202, 202]
```

2026-11-19 202 → 2026-12-18 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2113ccc68e3e` · [字段定义](../../DATASET.md)*
