# janhq/jan

⭐ 46,861 · Rust · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/janhq/jan) · [官网](https://jan.ai/) · 组织维护

**给个人用户的本地离线 LLM 客户端：下载并运行模型**

基于 Tauri 与 llama.cpp 的桌面应用，可在本地下载并运行 HuggingFace 上的 LLM（Llama、Gemma、Qwen 等）。支持接入 OpenAI、Anthropic、Groq、Mistral 等云端模型，提供 localhost:1337 的 OpenAI 兼容 API 服务器，并集成 MCP 以支持 agent 能力。提供 Windows/macOS/Linux 安装包与源码构建途径，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 14,161 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 本地下载并运行 HuggingFace 上的 LLM
- localhost:1337 提供 OpenAI 兼容 API 服务器
- MCP 集成支持 agentic 能力
- 多种引擎变体（cpu/vulkan/metal/cuda12/cuda13/hip）

## 适用场景

- 在无网络或注重隐私的环境下离线运行本地大模型
- 把本地模型作为 OpenAI 兼容 API 供其他应用调用
- 通过 MCP 让本地模型执行 agent 任务

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L62: - **Local AI Models**: Download and run LLMs (Llama, Gemma, Qwen, GPT-oss etc.) from HuggingFace
> L63: - **Cloud Integration**: Connect to GPT models via OpenAI, Claude models via Anthropic, Mistral, Groq, MiniMax, and
> L65: - **OpenAI-Compatible API**: Local server at `localhost:1337` for other applications

## 星数曲线

```mermaid
xychart-beta
    title "janhq/jan 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 45976 --> 46920
    line [46054, 46140, 46209, 46247, 46262, 46284, 46310, 46339, 46365, 46420, 46459, 46489, 46509, 46568, 46595, 46617, 46630, 46653, 46670, 46681, 46708, 46737, 46756, 46774, 46801, 46821, 46842]
```

2026-11-25 46,054 → 2026-12-24 46,842（+788）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-18 · 置信度 high · 依据 README sha `d57be3b9a58d` · [字段定义](../../DATASET.md)*
