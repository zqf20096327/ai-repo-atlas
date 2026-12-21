# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包：训练/微调/评估/推理一体化**

从 OpenNMT-py 衍生的 PyTorch 语言建模工具包，覆盖 Transformer 编码器、解码器与编码-解码架构的训练、微调（LoRA、量化微调）、评估（BLEU/chrF/TER/COMET 等）与推理服务（FastAPI 服务器，提供 OpenAI 与 Anthropic 风格 API）。支持加载 Hugging Face 检查点并转换为自有产物，附带浏览器工作区（聊天、翻译、OCR、RAG）。默认 pip 安装为纯 Python、CPU 可完整运行；量化推理路径需从源码编译扩展或使用 CUDA 预编译 wheel/Docker 镜像。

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

- 训练、微调、评估、推理服务一体化工具链
- 支持多类 Hugging Face 检查点家族（Qwen/Gemma/Mistral/Llama/Whisper/COMET 等）
- FastAPI 推理服务器提供 OpenAI 与 Anthropic 风格 API
- 内置浏览器工作区：聊天、翻译、OCR、RAG 与基准测试

## 适用场景

- 训练或微调自定义语言模型架构
- 本地或服务器上部署聊天/翻译/OCR 推理 API
- 用 COMET/XCOMET 等评分器估计翻译质量
- 在 CPU 上跑小型翻译实验教程

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L7: encoder-decoder models in a compact, modular codebase built for experimentation.
> L170: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-19", "2026-12-21"]
    y-axis "stars" 200 --> 203
    line [202, 201, 201]
```

2026-11-22 202 → 2026-12-21 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d0c656207b2` · [字段定义](../../DATASET.md)*
