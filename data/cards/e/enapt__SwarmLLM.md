# enapt/SwarmLLM

⭐ 114 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**在本地与多机协作运行开源大模型的桌面应用与 API 服务器**

Rust 编写的单二进制应用：内置 ChatGPT 风格聊天界面（支持 21 种语言），同时在 localhost:8800 提供 OpenAI 与 Anthropic 兼容 API（chat completions、Responses、embeddings、tool calls、MCP server）。模型以 GGUF 分片形式从 Hugging Face 获取，多台机器通过 libp2p（QUIC/TCP、hole punching、Kademlia 索引）按流水线并行共同运行 27B–70B 模型；自带基于 Candle 的推理引擎与投机解码辅助模型。无中央服务器、无账号、自动更新。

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

- OpenAI/Anthropic 兼容 API，可接入 Claude Code、Continue、Cline、Open WebUI 等
- 跨互联网流水线并行：多机各持模型分片接力推理，最高支持 70B
- 基于 Candle 的自有推理引擎，含 CUDA 内核与投机解码辅助模型
- 单二进制、自动更新、模型分片经哈希校验

## 适用场景

- 在自己电脑上离线运行私有聊天助手，对话不出本机
- 让 Claude Code 等编码工具使用本地开源模型，无按 token 计费
- 多台设备组网协作运行单机装不下的大模型
- 为家庭、办公室或学校的应用与智能家居接入本地 AI API

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L42: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L180: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L217: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 92 --> 116
    line [94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112, 114, 114]
```

2026-11-30 94 → 2026-12-29 114（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0346286ab227` · [字段定义](../../DATASET.md)*
