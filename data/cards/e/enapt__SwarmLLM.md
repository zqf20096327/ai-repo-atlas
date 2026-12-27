# enapt/SwarmLLM

⭐ 114 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源聊天模型的桌面应用，可跨设备分布式跑大模型**

Rust 编写的单二进制应用，在 Windows/Mac/Linux 本地运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等），提供 ChatGPT 风格聊天界面与兼容 OpenAI/Anthropic 协议的 localhost:8800 API（含 Responses API、embeddings、工具调用、MCP server）。特色机制：基于 libp2p 的点对点分布式推理，多台机器按 pipeline-parallel 各持模型分层协同运行单机装不下的模型（至 70B），小模型投机解码降低长链路延迟，自研 Candle 推理引擎与 CUDA kernel。无账号、无订阅、自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API：chat completions、Responses API、Anthropic Messages、embeddings、tool calls、MCP server
- 基于 libp2p 的跨互联网 pipeline-parallel 分布式推理，模型按层分片、哈希校验
- 自研 Candle 推理引擎，含 CUDA kernel 与 x86/Apple 芯片手写优化
- 免安装单二进制，自动更新，提供 Docker 与 .deb/.rpm 部署

## 适用场景

- 在自己的电脑上私密运行聊天助手，对话不出本机
- 把 Claude Code、Continue、Cline 等编码工具指向本地开源模型
- 多台家用/办公设备组网协同运行 27B–70B 模型
- 为 Home Assistant、agent 框架等提供本地 API 后端

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L202: - **Pipeline-parallel across the internet.** A planner prices the ways to

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 92 --> 113
    line [93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112, 112]
```

2026-11-28 93 → 2026-12-27 112（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `051f6c903187` · [字段定义](../../DATASET.md)*
