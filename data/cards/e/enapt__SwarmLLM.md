# enapt/SwarmLLM

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**在个人电脑上运行开源聊天模型，并可联网分片协同运行超大模型**

以 Rust 编写的单二进制桌面应用：本地运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等）提供类 ChatGPT 网页聊天界面，同时开放 localhost:8800 上的 OpenAI/Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、tool calls、MCP server）。当模型超过单机容量时，通过 libp2p 点对点网络将模型按层切分到多台计算机流水线协同推理，支持最高 70B 参数模型。提供 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm 包，支持自动更新、21 种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，可对接 OpenAI SDK、Claude Code、Continue、Cline、Home Assistant 等
- 基于 libp2p 的流水线并行：多台计算机各持模型分片协同推理，含投机解码与分片哈希校验
- 自研推理引擎（基于 Candle，含 CUDA kernel 与 x86/Apple 芯片调优代码），单二进制无运行时依赖
- 安装包、Docker、.deb/.rpm 多种分发方式，应用自动更新

## 适用场景

- 在本地电脑离线运行私有聊天助手，对话不出本机
- 把 Claude Code、Cline 等编码工具指向本地 API 使用开源模型
- 多台家庭/办公设备组网协同运行单机放不下的大模型
- 利用无显卡的旧电脑以 CPU 参与网络共享算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L177: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L214: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 89 --> 107
    line [90, 91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106]
```

2026-11-19 90 → 2026-12-18 106（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ce9ff4b70c45` · [字段定义](../../DATASET.md)*
