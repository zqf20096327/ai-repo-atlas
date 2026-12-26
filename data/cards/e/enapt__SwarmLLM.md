# enapt/SwarmLLM

⭐ 112 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**本地运行开源聊天模型、多机联网协作跑大模型的桌面应用**

以单个 Rust 二进制分发的应用：在本机以聊天界面运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等），模型按层切分后可由多台计算机通过 libp2p 点对点网络流水线协作运行 27B–70B 级模型。同时提供 localhost:8800 上 OpenAI/Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、tool calls、MCP server），可对接 OpenAI SDK、Claude Code、Continue、Cline、Home Assistant 等。支持 Windows/macOS/Linux 安装包、Docker 与 .deb/.rpm，应用自动更新，含 21 种语言界面。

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

- 单二进制本地运行 GGUF 模型，无 Python 依赖，自动更新
- 模型按层切分多机协作：基于 libp2p（QUIC/TCP、hole punching、Kademlia）的流水线并行
- OpenAI 与 Anthropic 兼容 API：chat completions、Responses、Messages、embeddings、tool calls、MCP server
- 自研推理引擎（基于 Candle，含 NVIDIA CUDA 内核与 x86/Apple 芯片手写代码）

## 适用场景

- 在没有账号和订阅的前提下在个人电脑上私下聊天
- 把 Claude Code、Continue、Cline 等编码工具指向本地 API 使用开源模型
- 在本地网络内把多台电脑组成一组，一起运行单机放不下的大模型
- 让家里的旧电脑以 CPU 运行小模型并给网络中的其他设备出力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: **Free AI on your own computer — and when a model is too big for it,
> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 92 --> 113
    line [93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112]
```

2026-11-27 93 → 2026-12-26 112（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1afad2161bae` · [字段定义](../../DATASET.md)*
