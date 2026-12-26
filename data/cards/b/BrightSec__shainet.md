# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 编写的神经网络训练与 LLM 推理库**

SHAInet 是用纯 Crystal 编写的神经网络库，最初用于仿生神经网络研究，后发展为通用训练与推理库。提供 CPU 与 CUDA GPU 加速、多种层类型与激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式读取；并通过 SafeTensors 导入 HuggingFace 模型、直接加载 GGUF 文件（含 Ollama blob），支持 LLaMA/Mistral/Qwen 系列推理、KV-cache、量化权重内核与 MoE expert offload，另提供 OpenAI 兼容的 TTS 端点。通过 shard.yml 安装，GPU 内核需编译构建。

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

- 支持 CPU 与 CUDA GPU，自动检测并启用 GPU 加速
- 直接加载 GGUF（含 Ollama blob），支持 Q4_K/Q6_K 与 i-quant 量化内核
- MoE expert offload 与逐层设备放置，可在小显存卡上运行大模型
- 训练算法含 SGD、Adam、iRprop+，支持流式数据读取

## 适用场景

- 在 Crystal 项目中训练与运行神经网络
- 无需 Python 环境在 GPU 上做 LLM 本地推理
- 用 Qwen3-TTS 做文本转语音与声音克隆
- 在 16 GB 显存卡上运行 27B 级量化模型

## 场景标签

`推理引擎` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
> L7: - CPU and GPU (CUDA) support
> L12: - LLM inference: LLaMA, Mistral, Qwen2, Qwen3, Qwen3-MoE, Qwen3.5 and Qwen4-35B-A3B

## 星数曲线

```mermaid
xychart-beta
    title "BrightSec/shainet 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 197 --> 199
    line [198, 198]
```

2026-11-27 198 → 2026-12-26 198（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `712519e8f50a` · [字段定义](../../DATASET.md)*
