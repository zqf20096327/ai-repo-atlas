# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包，覆盖训练到服务**

源自 OpenNMT-py 的 PyTorch 语言建模工具包，支持训练、微调、评估与部署 encoder/decoder/encoder-decoder 架构，覆盖文本生成、机器翻译、翻译质量评分、OCR 与语音识别。提供 CLI 推理、FastAPI 服务（OpenAI/Anthropic 风格 API）、浏览器工作台（Chat/Translate/OCR/RAG/监控），支持加载 Hugging Face 检查点、LoRA、DPO/REINFORCE 训练与投机解码。默认 wheel 安装为 CPU 可用，GPU 功能需 CUDA 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/微调/评估/服务一体化，支持 Transformer、RNN、LoRA 与多 GPU
- FastAPI 服务暴露 OpenAI 与 Anthropic 风格 API
- 原生 COMET/KIWI/XCOMET/MetricX 评估与 BLEU/chrF/TER 指标
- MTP 与 DFlash2 投机解码，附带浏览器工作台（含 RAG 与基准）

## 适用场景

- 训练或微调自定义翻译、对话与多模态模型
- 通过 CLI 或 API 部署翻译、OCR、语音识别推理服务
- 用 COMET 等评分器估计翻译质量
- 在单卡上预训练并评估小型语言模型

## 场景标签

`RAG` `语音识别` `OCR` `微调` · 领域:知识与检索

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L9: Use it for language generation, machine translation, neural translation scoring,
> L186: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-12-01 202 → 2026-12-30 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3cf285021aa2` · [字段定义](../../DATASET.md)*
