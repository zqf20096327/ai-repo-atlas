# eole-nlp/eole

⭐ 202 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包：训练/微调/评测/服务**

从 OpenNMT-py 衍生的语言建模工具包，提供训练、微调、评测与推理服务功能，覆盖编码器、解码器与编码-解码器架构，支持 LoRA、量化微调、张量并行与 BF16 训练。推理侧提供 FlashAttention KV 缓存、投机解码与 FastAPI 服务（OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages）。应用场景包括文本生成、机器翻译、翻译质量评分、OCR 与语音识别；默认 wheel 安装在 CPU 上即可完成训练、预测、转换与服务。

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

- 训练/微调/评测/服务一体化，支持 LoRA、量化与张量并行
- FastAPI 服务提供 OpenAI 风格与 Anthropic 风格 API
- 支持加载 Hugging Face checkpoint 并转换为 Eole 工件
- 内置浏览器工作区：Chat、翻译、OCR、RAG 与基准测试

## 适用场景

- 训练或微调自己的 Transformer 翻译模型
- 本地或 RunPod 部署带 OCR 与 RAG 的聊天工作区
- 批量翻译文档并用 COMET/XCOMET 估计翻译质量
- 从 CLI 运行模型或提供 OpenAI 风格推理 API

## 场景标签

`模型评测` `RAG` `语音识别` `OCR` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L178: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,
> L223: The default install is CPU-complete: training on local corpora, prediction,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 202]
```

2026-11-25 202 → 2026-12-24 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e84cd5ea4634` · [字段定义](../../DATASET.md)*
