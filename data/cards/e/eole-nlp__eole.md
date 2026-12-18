# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模训练与推理工具包**

从 OpenNMT-py 衍生的语言建模工具包，用统一的模块化代码库完成编码器、解码器、编码器-解码器架构的训练、微调、评估与服务。覆盖文本生成、机器翻译、翻译质量评分、OCR 视觉与语音识别任务，可加载 Hugging Face 系列检查点或训练自定义架构。提供 FastAPI 服务端（OpenAI/Anthropic 风格 API）、带浏览器界面的本地工作区、投机解码（MTP/DFlash2）与 COMET 等质量评估器；CUDA 扩展需从源码编译或使用预编译 wheel/Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/微调/评估/推理一体：支持 LoRA、量化微调、张量并行与 BF16 训练
- FastAPI 服务端提供 OpenAI 风格 Chat/Responses 与 Anthropic Messages API
- 投机解码 MTP 与 DFlash2，附带可复现的 JSON 基准报告
- 原生 BLEU/chrF/TER/COMET/KIWI/XCOMET/MetricX 评分器与 REINFORCE 强化学习

## 适用场景

- 训练或微调自己的翻译、对话、OCR 模型
- 用 OpenAI 风格 API 在本地部署 Qwen/Gemma 等检查点
- 用 COMET/XCOMET 评估翻译质量并对候选重排
- 通过本地工作区做带图对话、文档翻译与 RAG 问答

## 场景标签

`语音识别` `OCR` `微调` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L161: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9a2a8a515a3b` · [字段定义](../../DATASET.md)*
