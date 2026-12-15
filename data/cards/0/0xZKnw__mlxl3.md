# 0xZKnw/mlxl3

⭐ 11 · Rust · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/0xZKnw/mlxl3) · [官网](https://mlxl3.0xzknw.tech/) · 个人维护

**在 Apple Silicon 与 Windows GPU 上本地运行 EXL3 模型的桌面应用**

本地 AI 桌面应用与 CLI：直接执行 EXL3 压缩格式模型，提供文件/文件夹内工作的 Agent、Qwen Image 图像生成、Liquid d1 决策模型，以及 OpenAI/Anthropic/Ollama 兼容的本地 API 服务器和测量用 Lab。macOS 版基于 Rust+MLX+Metal 自研引擎，为参考实现；Windows 版运行上游 ExLlamaV3。模型、对话、生成图像均保留本地。macOS 提供 DMG/一键脚本/Homebrew 安装，Windows 提供 setup.exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EXL3 压缩检查点直接执行，macOS 引擎为 Rust+MLX+Metal，Windows 用 ExLlamaV3
- Agent 逐轮记录文件变更供审查，读写/执行命令/联网为独立开关，破坏性命令需批准
- 内置 Quantization Studio 在 Mac 上将 Safetensors 模型转换为 EXL3
- 同时提供 OpenAI Chat Completions、Anthropic Messages、Ollama API 三类兼容端点

## 适用场景

- 在笔记本或游戏 PC 上本地下载并运行量化大模型
- 让 Agent 在指定文件夹中读写文件、执行命令并提交变更供审查
- 把本地模型暴露为 OpenAI/Anthropic/Ollama 兼容 API 供其他客户端调用
- 本地生成图像并对文本/图像/音频做单次前向的概率判定

## 场景标签

`推理引擎` `模型量化` `编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  EXL3 models on Apple Silicon and Windows GPUs: an agent that works in your folders,
> L113: Keep a model resident behind **OpenAI, Anthropic and Ollama-compatible APIs** on loopback or your local network, w
> L49: |Engine|MLXL3 engine: Rust, Apple MLX and custom Metal kernels|Upstream ExLlamaV3 in a private, managed Python runt

## 星数曲线

```mermaid
xychart-beta
    title "0xZKnw/mlxl3 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-15 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7b3bfa90c3eb` · [字段定义](../../DATASET.md)*
