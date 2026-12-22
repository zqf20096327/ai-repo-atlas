# eole-nlp/eole

⭐ 202 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包，覆盖训练到部署**

由 OpenNMT-py 衍生的语言建模工具包：在统一的模块化代码库中训练、微调、评估和部署 encoder、decoder 及 encoder-decoder 架构模型，应用场景涵盖文本生成、机器翻译、翻译质量评分、OCR 与语音识别。可直接加载 Hugging Face checkpoint（支持 Qwen、Gemma、Mistral、Llama 等家族），也可训练自定义架构。内置 FastAPI 推理服务（OpenAI/Anthropic 风格 API）、COMET 等评估器、REINFORCE 强化学习训练、投机解码加速，并附带本地浏览器工作台（Chat/Translate/OCR/RAG/监控）。默认 pip 安装为纯 CPU 可用，量化推理路线需从源码编译扩展或使用 Docker 镜像。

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

- 训练、微调、评估、推理服务一体化的模块化工具包
- 支持 Hugging Face checkpoint 加载与 LoRA、量化微调
- FastAPI 服务暴露 OpenAI/Anthropic 风格 API，支持 MTP 与 DFlash2 投机解码
- 内置 BLEU/chrF/COMET 等评估器与本地浏览器工作台

## 适用场景

- 训练或微调自己的翻译、对话模型
- 用 CLI 或 API 部署 Hugging Face 模型做推理服务
- 批量翻译并评估译文质量（COMET/XCOMET）
- 本地运行 OCR、语音转写与文档问答工作台

## 场景标签

`微调` `模型训练` `推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L171: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-19", "2026-12-22"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202]
```

2026-11-23 202 → 2026-12-22 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c93f421242d2` · [字段定义](../../DATASET.md)*
