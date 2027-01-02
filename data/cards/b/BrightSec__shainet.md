# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2027-01-01 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 编写的神经网络库，支持训练与本地 LLM 推理**

SHAInet 是用纯 Crystal 编写的神经网络库，最初面向仿生神经网络研究，现作为通用库用于训练和运行神经网络。提供多种层类型、激活函数与训练算法（SGD、Adam、iRprop+），支持 CPU 与 CUDA GPU。支持通过 SafeTensors 导入 HuggingFace 模型，无需 Python；可加载 GGUF 文件与 Ollama blob，运行 LLaMA、Mistral、Qwen 系列，提供 KV 缓存、量化权重、MoE 专家 offload，以及 OpenAI 兼容的语音端点。安装方式为 shard.yml 依赖或 git clone 后 make install；CUDA 为可选路径，需编译内核。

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

- CPU 与 CUDA GPU 双路径，CUDA 自动检测
- 直接加载 GGUF 文件与 Ollama blob，支持 Q4_K/Q6_K 及 i-quant 量化内核
- 支持 LLaMA、Mistral、Qwen2/Qwen3/Qwen3.5/Qwen4 系列 GGUF 推理
- Qwen3-TTS 语音合成与 OpenAI 兼容 /v1/audio/speech 端点

## 适用场景

- 在 Crystal 项目中训练和运行神经网络
- 不依赖 Python 在本地加载 GGUF 模型做 LLM 推理
- 在小显存 GPU 上运行 MoE 大模型

## 场景标签

`推理引擎` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `74052874b6c0` · [字段定义](../../DATASET.md)*
