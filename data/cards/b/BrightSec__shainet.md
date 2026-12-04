# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-03 · [GitHub](https://github.com/BrightSec/shainet) · 个人维护

**纯 Crystal 的神经网络库：训练并运行神经网络与本地 LLM 推理**

以纯 Crystal 编写的神经网络库，最初用于生物学启发的神经网络研究，现支持通用训练与推理：多种层类型与激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式训练，支持 CPU 与 GPU (CUDA)。另提供 LLM 推理能力：通过 SafeTensors 或 GGUF（含 Ollama blob）加载 LLaMA、Mistral、Qwen 系列模型，含 KV-cache、Q8/Q4 量化、MoE 专家 offload 与自动层放置，附 OpenAI 兼容 API 服务器与编码 agent 示例。安装通过 shard.yml 依赖；GPU 加速需 CUDA Toolkit。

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

- 纯 Crystal 实现神经网络训练与推理，支持 CPU 与 CUDA GPU
- 加载 GGUF/Ollama blob 与 HuggingFace SafeTensors 模型（LLaMA/Mistral/Qwen 系列）
- KV-cache 解码、Q8/Q4 量化与 MoE 专家 offload
- 附 OpenAI 兼容 API 服务器与 tool-using coding agent 示例

## 适用场景

- 在 Crystal 项目中训练神经网络做分类等任务
- 不依赖 Python 在本地运行 LLaMA/Qwen 等模型的推理
- 通过 OpenAI 兼容端点把本地模型接入现有客户端
- 在显存有限的 GPU 上运行大参数量 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
> L12: - LLM inference: LLaMA, Mistral, Qwen2, Qwen3, Qwen3-MoE, and Qwen3.5

## 星数曲线

```mermaid
xychart-beta
    title "BrightSec/shainet 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 197 --> 199
    line [198, 198]
```

2026-11-01 198 → 2026-12-04 198（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `afc5d5bb67eb` · [字段定义](../../DATASET.md)*
