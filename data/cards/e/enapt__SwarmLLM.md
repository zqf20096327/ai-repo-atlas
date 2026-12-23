# enapt/SwarmLLM

⭐ 109 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**本地及跨机协同运行开源大模型的应用，提供 OpenAI/Anthropic 兼容 API**

Rust 编写的单二进制应用：本地运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等），并可将模型切层分布到互联网上的多台计算机协同推理（最大 70B）。提供 ChatGPT 风格聊天界面与 localhost:8800 上的 OpenAI/Anthropic 兼容 API（chat completions、Responses、embeddings、tool calls、MCP）。推理引擎基于 Candle 自研 CUDA 内核；用 libp2p 做 P2P 组网，模型分片按哈希校验。支持自动更新、21 种语言界面、手机访问。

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

- 模型分层流水线并行，跨互联网协同运行单机放不下的模型（至 70B）
- OpenAI 与 Anthropic 兼容 API，含 Responses API、embeddings、tool calls 与 MCP 服务器
- 自研 Candle 推理引擎，NVIDIA CUDA 内核与 x86/Apple 处理器调优代码
- 无中心服务器，libp2p P2P 组网，模型分片到货与启动时哈希校验

## 适用场景

- 在本地电脑上无账号、无订阅地运行开源聊天模型
- 让 Claude Code、Continue、Cline 等编码工具指向本地 API 使用开源模型
- 多台家用/办公电脑组网共同运行大参数模型
- 利用旧电脑贡献算力给 swarm 并免费使用其模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L214: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 90 --> 110
    line [91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 109]
```

2026-11-24 91 → 2026-12-23 109（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e610060cf5aa` · [字段定义](../../DATASET.md)*
