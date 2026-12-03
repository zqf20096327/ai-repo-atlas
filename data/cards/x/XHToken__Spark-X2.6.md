# XHToken/Spark-X2.6

⭐ 948 · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/XHToken/Spark-X2.6) · [官网](https://xhtoken.ai/) · 组织维护 · 中文 README

**面向端侧部署的开源 4B/1.7B 智能体语言模型系列**

Spark-X26 是 XHToken 发布的开源端侧语言模型系列（4B 与 1.7B），定位为在设备端运行、处理工具调用与多步规划等智能体任务。README 提供 FAQ、模型下载入口（Hugging Face/ModelScope/Ollama）、基准评测结果，并给出多种本地推理路径：Transformers、SGLang、vLLM、MLX、llama.cpp、Ollama、LM Studio、Unsloth，含 Docker 镜像与 OpenAI 兼容 API 服务器部署方式，另附微调建议（Llama-Factory）与引用信息。模型采用 Apache 2.0 许可，架构沿用上一代，通过后训练获得能力提升。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 4B 与 1.7B 两个规格的端侧模型，Hugging Face/ModelScope/Ollama 多平台下载
- 支持三档思考预算（none/low/high），可在推理质量与延迟间配置
- 多种本地运行路径：Transformers、SGLang、vLLM、MLX、llama.cpp、Ollama、LM Studio
- 1,048,576 token 最大上下文的 OpenAI 兼容 API 服务器部署

## 适用场景

- 在本地设备上运行模型进行工具调用与多步规划的智能体任务
- 用 vLLM/SGLang 在 NVIDIA GPU 或昇腾 NPU 上部署推理服务
- 在 Apple Silicon 或 Linux CPU 上用 MLX/llama.cpp 运行本地模型
- 使用 Llama-Factory 对模型进行微调

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: Building on the Spark-X2.5, we introduce **Spark-X2.6-4B&1.7B**, the latest generation of our compact, general-purp
> L234: ### llama.cpp
> L249: ### Ollama

## 星数曲线

```mermaid
xychart-beta
    title "XHToken/Spark-X2.6 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 832 --> 958
    line [872, 873, 877, 842, 900, 903, 904, 907, 910, 913, 916, 919, 921, 925, 928, 932, 935, 942, 944, 946, 947, 946, 948]
```

2026-10-31 872 → 2026-12-03 948（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `21fec622a844` · [字段定义](../../DATASET.md)*
