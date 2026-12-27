# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模训练与服务工具包**

从 OpenNMT-py 衍生的语言建模工具包，支持 encoder/decoder/encoder-decoder 架构的训练、微调、评估与推理服务，覆盖文本生成、机器翻译、翻译质量评分、OCR 与语音识别任务。以 pip 安装，默认 CPU 完整可用；提供 FastAPI 推理服务器（OpenAI/Anthropic 风格 API）、本地浏览器工作台（Chat/Translate/OCR/RAG）、DFlash2 投机解码与多种量化后端。训练侧支持 LoRA、DPO/REINFORCE/GRPO，其中部分方法仅计划未实现。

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

- 训练、微调、评估、推理服务一体化，CPU 默认安装完整可用
- FastAPI 服务器提供 OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages API
- 支持加载 Hugging Face checkpoint（Qwen/Gemma/Mistral/Llama/Whisper/COMET 等）
- 含投机解码（MTP/DFlash2）、CTranslate2 与 oneDNN 等可选推理后端

## 适用场景

- 训练或微调自己的翻译、对话、评分模型
- 在本地或 RunPod 部署带聊天、翻译、OCR、RAG 的工作台
- 用 COMET/XCOMET 评估翻译质量
- 通过 API 服务托管转换后的 HF 模型

## 场景标签

`RAG` `OCR` `微调` `模型量化` · 领域:知识与检索

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L7: encoder-decoder models in a compact, modular codebase built for experimentation.

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-27"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-11-28 202 → 2026-12-27 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2b0427a71cc0` · [字段定义](../../DATASET.md)*
