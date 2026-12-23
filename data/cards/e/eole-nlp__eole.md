# eole-nlp/eole

⭐ 202 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模训练与推理工具包**

从 OpenNMT-py 衍生的语言建模工具包，覆盖训练、微调、评估与推理服务全流程：支持 encoder/decoder/encoder-decoder 架构、LoRA 与量化微调、张量并行、BF16 训练；推理端提供 FlashAttention KV 缓存、CUDA/Triton 内核、投机解码（MTP/DFlash2）与量化路线；服务端内置 FastAPI 服务器，暴露 OpenAI/Anthropic 风格 API。可加载 Hugging Face 检查点，附带本地浏览器工作区（Chat/翻译/OCR/RAG）。默认 wheel 安装即可在 CPU 上完成训练与推理，量化路线需从源码编译扩展或用 Docker。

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

- 训练/微调/评估/推理服务一体化，支持 Transformer、RNN、LoRA 与量化微调
- FastAPI 服务支持 OpenAI 风格 Chat/Responses 与 Anthropic Messages API
- 支持投机解码（MTP、DFlash2）与 COMET/XCOMET 等翻译质量评估
- 默认 PyPI wheel 纯 Python，CPU 即可完成训练、预测与部署

## 适用场景

- 训练或微调自己的翻译、对话、OCR、语音识别模型
- 用 OpenAI 风格 API 在本地部署 Hugging Face 检查点
- 批量翻译打分并用 COMET/MetricX 估计翻译质量
- 在 RunPod 或自有 GPU 上运行带浏览器界面的本地工作区

## 场景标签

`微调` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L7: encoder-decoder models in a compact, modular codebase built for experimentation.
> L171: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 202]
```

2026-11-24 202 → 2026-12-23 202（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f51131310823` · [字段定义](../../DATASET.md)*
