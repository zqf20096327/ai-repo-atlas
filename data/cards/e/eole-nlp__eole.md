# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包，训练微调评估推理一体**

由 OpenNMT-py 衍生的语言建模工具包，覆盖训练、微调、评估与推理服务，支持 encoder/decoder/encoder-decoder 架构、LoRA、量化微调、张量并行与 BF16 训练。推理侧提供 FlashAttention KV 缓存、Triton/CUDA 内核、投机解码（MTP/DFlash2）与 FastAPI 服务器，兼容 OpenAI/Anthropic 风格 API。可加载 Hugging Face 各主流模型家族 checkpoint，内置含 Chat/翻译/OCR/RAG 的本地工作区。默认 pip 安装为纯 CPU 可用，量化路线需自行编译 CUDA 扩展或用 Docker/预编译 wheel。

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

- 训练/微调/评估/推理服务一体化，支持 LoRA 与量化微调
- FastAPI 服务兼容 OpenAI/Anthropic 风格 API
- 支持 DFlash2/MTP 投机解码与 COMET/XCOMET 等翻译质量评估
- 内置浏览器工作区：Chat、翻译、OCR、RAG 与基准测试

## 适用场景

- 训练或微调自己的翻译与对话模型
- 本地部署 API 服务跑 Qwen/Gemma 等开源 checkpoint
- 用 COMET/MetricX 评估机器翻译质量
- 本地工作区做文档 OCR 与 RAG 问答

## 场景标签

`微调` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L151: - **Training and fine-tuning:** Transformer encoder, decoder, and encoder-decoder
> L161: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 200 --> 203
    line [202, 201]
```

2026-11-20 202 → 2026-12-19 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa90e29cb4be` · [字段定义](../../DATASET.md)*
