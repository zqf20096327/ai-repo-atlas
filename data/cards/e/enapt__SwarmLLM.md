# enapt/SwarmLLM

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**本地+多机协同运行开源大模型的聊天应用与API服务器**

Rust 编写的单程序应用：提供 ChatGPT 风格聊天界面（浏览器打开），以及 OpenAI/Anthropic 兼容的本地 API（localhost:8800），支持 chat completions、Responses、Anthropic Messages、embeddings、MCP server。核心机制是把 GGUF 模型切片，多台计算机经 libp2p P2P 网络按 pipeline-parallel 协作运行单机放不下的模型（至 70B），推理引擎基于 Candle，带自研 CUDA kernel。提供 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm，自动更新。速度数据来自项目自测笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，含 Responses API、工具调用、MCP server
- 模型分片跨互联网 pipeline-parallel，多机协作运行 27B–70B 模型
- 自研推理引擎基于 Candle，自带 CUDA kernel 与 x86/Apple 芯片调优代码
- libp2p P2P 网络，无中心服务器，模型分片按哈希校验

## 适用场景

- 在自己电脑上运行私人助手，对话不出本机
- 把 Claude Code、Continue、Cline 等编码工具指向本地开源模型
- 家用/办公多台电脑组网协作运行单机放不下的大模型
- 旧电脑无显卡也能用处理器运行小模型并为 swarm 提供算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L177: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L208: - **Peer-to-peer networking on libp2p.** QUIC and TCP, hole punching and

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d2ef0418faa6` · [字段定义](../../DATASET.md)*
