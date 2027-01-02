# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 编写的神经网络库：训练与推理，含 LLM/GGUF 加载**

用纯 Crystal 实现的神经网络库，最初用于生物学启发的神经网络研究，现发展为通用库，支持多层结构与多种激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式读取。提供 CPU 与 CUDA GPU 两种运行路径，可直接加载 GGUF 文件（含 Ollama blob）并运行 LLaMA/Mistral/Qwen 系列模型推理，内置 KV-cache、量化与 MoE 专家 offload，另提供 Qwen3-TTS 语音生成与 OpenAI 兼容端点。以 Crystal shard 形式分发，GPU 需安装 CUDA Toolkit 并编译内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 与 GPU (CUDA) 双路径，可自动检测 CUDA
- 直接加载 GGUF/Ollama blob，权重在 GEMV/GEMM 内核内反量化
- LLM 推理支持 LLaMA、Mistral、Qwen2/3/4 系列，含 KV-cache 与 MoE 专家 offload
- 多种训练算法（SGD、Adam、iRprop+）与流式数据支持

## 适用场景

- 在 Crystal 项目中训练和运行自定义神经网络
- 无需 Python 环境直接加载 GGUF 模型做本地推理
- 在小显存 GPU 上运行大型 MoE 模型（专家 offload）
- 从文本描述生成语音或克隆声音（Qwen3-TTS）

## 场景标签

`语音合成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
> L11: - HuggingFace model import via SafeTensors (no Python required)
> L12: - LLM inference: LLaMA, Mistral, Qwen2, Qwen3, Qwen3-MoE, Qwen3.5 and Qwen4-35B-A3B

## 星数曲线

```mermaid
xychart-beta
    title "BrightSec/shainet 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 197 --> 199
    line [198, 198]
```

2026-12-03 198 → 2027-01-02 198（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `755e244019b9` · [字段定义](../../DATASET.md)*
