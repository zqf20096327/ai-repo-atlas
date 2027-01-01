# eole-nlp/eole

⭐ 201 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/eole-nlp/eole) · [官网](https://eole-nlp.github.io/eole) · 组织维护

**基于 PyTorch 的开源语言建模工具包：训练、微调、评估与推理服务**

由 OpenNMT-py 衍生的语言建模工具包，覆盖训练、微调、评估与推理服务全流程，支持 encoder、decoder、encoder-decoder 架构及 LoRA、量化微调、张量并行、BF16 训练。推理侧提供 KV 缓存、CUDA/Triton 内核、推测解码、前缀缓存等机制；服务侧内置 FastAPI 服务器，暴露 OpenAI 风格与 Anthropic 风格接口。评估支持 BLEU、chrF、COMET、MetricX 等指标。默认安装即具备完整 CPU 功能，GPU 相关功能需 CUDA 环境；DPO/GRPO/PPO 部分声明为计划而未实现。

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

- 训练/微调/评估/服务一体化，支持 Transformer、RNN enc-dec 等架构与 LoRA、量化微调
- FastAPI 服务器提供 OpenAI 风格 Chat/Responses 与 Anthropic 风格 Messages 接口
- 支持加载 Hugging Face 检查点（Qwen、Gemma、Mistral、Llama、Whisper 等）
- 默认 wheel 安装即为 CPU 完整功能；提供 eole doctor 安装检查命令

## 适用场景

- 训练或微调自己的翻译、语言模型并在单卡/多卡上部署
- 通过 CLI 或 API 服务运行 Hugging Face 检查点做翻译、聊天、OCR、语音识别
- 用 COMET/XCOMET 等指标评估翻译质量
- 在 CPU 上完成小型模型的训练与预测实验

## 场景标签

`微调` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Eole is an open language modeling toolkit built on PyTorch, originally spun off
> L6: from OpenNMT-py. Train, fine-tune, evaluate, and serve encoder, decoder, and
> L193: - **Serving:** FastAPI server with native inference, OpenAI-style Chat and Responses,

## 星数曲线

```mermaid
xychart-beta
    title "eole-nlp/eole 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-22", "2026-12-25", "2027-01-01"]
    y-axis "stars" 200 --> 203
    line [202, 201, 202, 201, 201]
```

2026-12-03 202 → 2027-01-01 201（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6a77b239bad5` · [字段定义](../../DATASET.md)*
