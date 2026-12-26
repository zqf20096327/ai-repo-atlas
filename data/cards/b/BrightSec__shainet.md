# BrightSec/shainet

⭐ 198 · Crystal · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BrightSec/shainet) · 组织维护

**纯 Crystal 的神经网络库：训练网络并本地运行 LLM 推理**

SHAInet 是用纯 Crystal 编写的神经网络库，最初为生物启发式神经网络研究而建，后发展为通用训练与推理库。功能包括 CPU 与 CUDA GPU 加速、多种层与激活函数、SGD/Adam/iRprop+ 等训练算法、大数据集流式读取；推理侧支持从 GGUF（含 Ollama blob）与 HuggingFace SafeTensors 直接加载 LLaMA/Mistral/Qwen 系列，提供 KV-cache、量化权重内核、MoE 专家显存缓存、Qwen3-TTS 语音合成及 OpenAI 兼容端点。TransformerBlock 训练仅支持 SGD，量化与 embedding 块不可通过 Network#train 训练。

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

- 纯 Crystal 实现，SafeTensors 加载无需 Python/PyTorch
- GGUF 直接加载：Q4_K/Q6_K 及 i-quant 系列专用内核，层级自动放置于 GPU/主机
- MoE 专家 offload 与 LRU 设备缓存，支持在 16 GB 显卡运行 27B 级模型
- CUDA/cuDNN 加速、TF32 精度控制与 MTP 投机解码

## 适用场景

- 在 Crystal 项目中训练和运行神经网络
- 无 Python 环境下本地加载并推理 GGUF/SafeTensors 格式的 LLM
- 小显存显卡上运行 MoE 大模型
- 通过 OpenAI 兼容端点提供文本与语音生成服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: SHAInet (Super Human Artificial Intelligence Network) is a neural network library written in pure Crystal. Originall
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f9db5bae51d4` · [字段定义](../../DATASET.md)*
