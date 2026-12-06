# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-04 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 神经网络库：训练网络并本地推理 LLM 与 TTS**

纯 Crystal 编写的神经网络库，最初用于生物学启发的神经网络研究，后发展为通用的训练与运行神经网络库。支持 CPU 与 CUDA GPU、多种层类型与激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式读取。支持 GGUF 直接加载（Ollama blob 或 .gguf 文件）与 HuggingFace SafeTensors 导入（无需 Python），运行 LLaMA/Mistral/Qwen 系列推理，含 KV-cache、量化权重、MoE 专家 offload、投机解码，并可通过 Qwen3-TTS 提供语音合成与 OpenAI 兼容的 /v1/audio/speech 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 与 CUDA GPU 支持，自动检测并可编译 CUDA kernel
- GGUF 与 HuggingFace SafeTensors 直接加载，无需 Python/PyTorch
- KV-cache、Q8/Q4 量化、MoE 专家 offload 与 MTP 投机解码
- Qwen3-TTS 语音合成：内置说话人、声音设计、声音克隆

## 适用场景

- 在 Crystal 项目中训练和运行神经网络
- 无 Python 环境下本地加载并推理 GGUF/SafeTensors 格式 LLM
- 在显存有限的 GPU 上运行大 MoE 模型（分层 offload 到主机内存）
- 部署 OpenAI 兼容的本地语音合成服务端点

## 场景标签

`语音合成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
> L7: - CPU and GPU (CUDA) support
> L12: - LLM inference: LLaMA, Mistral, Qwen2, Qwen3, Qwen3-MoE, Qwen3.5 and Qwen4-35B-A3B

## 星数曲线

```mermaid
xychart-beta
    title "BrightSec/shainet 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 197 --> 199
    line [198, 198]
```

2026-11-06 198 → 2026-12-06 198（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf1021899ef6` · [字段定义](../../DATASET.md)*
