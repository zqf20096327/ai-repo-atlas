# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 编写的通用神经网络库，支持训练与 LLM 推理**

SHAInet 是用纯 Crystal 编写的神经网络库，最初为生物启发式神经网络研究而建，现演化为训练与运行神经网络的通用库。功能涵盖多种层类型与激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式读取、CUDA GPU 加速；并支持经 SafeTensors 导入 HuggingFace 模型、直接加载 GGUF（含 Ollama blob），运行 LLaMA/Mistral/Qwen 系列的 LLM 推理，含 KV-cache、量化与 MoE 专家卸载，以及 Qwen3-TTS 语音合成。通过 shard.yml 引入，CUDA 为可选加速路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 CPU 与 GPU (CUDA)，可选 cuDNN，自动检测加速
- 直接加载 GGUF（Ollama blob 或 .gguf 文件），无需 Python
- 支持 LLaMA、Mistral、Qwen2/3 系列的 LLM 推理与 MoE 专家卸载
- 提供 Qwen3-TTS 文本转语音与 OpenAI 兼容 /v1/audio/speech 端点

## 适用场景

- 在 Crystal 项目中训练和运行神经网络
- 不依赖 Python 环境加载 GGUF 模型做本地 LLM 推理
- 小显存 GPU 上运行大型 MoE 模型（专家卸载到主机内存）
- 用 Qwen3-TTS 做文本转语音与声音克隆

## 场景标签

`推理引擎` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
> L12: - LLM inference: LLaMA, Mistral, Qwen2, Qwen3, Qwen3-MoE, Qwen3.5 and Qwen4-35B-A3B

## 星数曲线

```mermaid
xychart-beta
    title "BrightSec/shainet 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 197 --> 199
    line [198, 198]
```

2026-11-29 198 → 2026-12-28 198（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6869036b388b` · [字段定义](../../DATASET.md)*
