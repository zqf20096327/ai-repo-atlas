# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包：训练、微调、评估与部署**

EOLE 是源自 OpenNMT-py 的 PyTorch 语言建模工具包，覆盖训练、微调、评估与推理部署全流程，支持 encoder、decoder 与 encoder-decoder 架构，应用于文本生成、机器翻译、翻译质量评分、OCR 与语音识别。提供 CLI 与 FastAPI 推理服务（OpenAI/Anthropic 风格 API）、本地浏览器工作区（Chat/Translate/OCR/RAG），支持加载 Hugging Face checkpoint 或自行训练。默认 pip 安装即具备完整 CPU 能力，GPU 相关功能为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练/微调/评估/部署一体化：LoRA、DPO/REINFORCE/GRPO、张量并行、BF16 训练
- 推理优化：FlashAttention KV 缓存、CUDA/Triton 内核、投机解码（MTP/DFlash2）、量化推理
- FastAPI 服务支持 OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages API
- 内置本地浏览器工作区：多模态对话、文档翻译、OCR、RAG 与基准测试

## 适用场景

- 训练或微调自有机器翻译/对话模型
- 部署 OpenAI 风格 API 的本地推理服务
- 批量翻译与翻译质量评估（COMET/XCOMET/BLEU）
- 本地文档 OCR 与基于文档集的 RAG 问答

## 场景标签

`模型评测` `RAG` `OCR` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L176: - **Training and fine-tuning:** Transformer encoder, decoder, and encoder-decoder
> L186: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-28"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-11-29 202 → 2026-12-28 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `987294c3050f` · [字段定义](../../DATASET.md)*
