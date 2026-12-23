# asher/gmlx

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/asher/gmlx) · [官网](https://asher.github.io/gmlx/) · 个人维护

**在 Apple Silicon 上本地运行/服务/微调 GGUF 模型的推理平台**

面向 macOS 的本地推理平台，直接加载社区 K-quant 与 IQ-quant GGUF 文件并在 MLX Metal 内核上运行，无需转换。提供本地服务器暴露 OpenAI/Anthropic 兼容 API，支持连续批处理、提示缓存、KV 缓存量化与投机解码；附带终端/浏览器聊天、语音对话、图像与视频生成、ComfyUI 节点包，以及在量化权重上直接做 LoRA 训练、RLVR 强化学习与蒸馏。需 Apple Silicon Mac 与 macOS 26.2+，通过 Homebrew/uv/pip 安装；图像与视频生成要求 M3 芯片及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无转换直接加载 K/IQ-quant GGUF 文件，支持 56 种架构
- 单端口提供 OpenAI/Anthropic 兼容 API 与 embeddings、rerank、语音服务
- 在量化 GGUF 权重上直接 LoRA 训练与 RLVR（Dr.GRPO/GRPO/DAPO）
- 一条命令为 12 个编码 agent 客户端配置接入

## 适用场景

- 在 Mac 上本地跑开源模型并通过 API 接入工具
- 为编码 agent 配置本地模型后端
- 本地微调量化模型并生成 LoRA 适配器
- 本地 RAG 与语音应用搭建

## 场景标签

`推理引擎` `微调` `强化学习` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Run, serve and fine-tune GGUF models natively on Apple Silicon.
> L11: gmlx is a local inference platform for macOS. Chat with an open model in
> L81: - One port for OpenAI Chat Completions, OpenAI Responses, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "asher/gmlx 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 49 --> 59
    line [50, 51, 52, 53, 54, 55, 56, 57, 58, 57, 58, 58]
```

2026-11-24 50 → 2026-12-23 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7d6d5ad3aea3` · [字段定义](../../DATASET.md)*
