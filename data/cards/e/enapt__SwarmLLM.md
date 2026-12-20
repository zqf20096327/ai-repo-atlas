# enapt/SwarmLLM

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**在本机与跨机协作运行开源大模型的聊天应用及 OpenAI/Anthropic 兼容 API 服务器**

以 Rust 编写的单二进制应用：本地运行 Llama、Qwen、Gemma、Mistral 等开源模型，提供网页聊天界面；当模型超出单机容量时，多台计算机经 libp2p 组成对等网络，按流水线并行各自持有模型分段接力推理（最高至 70B）。对外暴露 localhost:8800 的 OpenAI 与 Anthropic 兼容 API，含 chat completions、Responses、embeddings、流式、工具调用与 MCP server。提供 Windows/macOS/Linux 安装包、Docker 与 .deb/.rpm。内置自研 Candle 推理引擎与 CUDA kernel。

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

- 跨互联网流水线并行：多机各持模型分段接力推理，最高 70B
- OpenAI/Anthropic 兼容 API，可接 Claude Code、Open WebUI、Home Assistant 等
- 基于 libp2p 的 P2P 网络：无中心服务器，穿透家用路由器
- 自研 Candle 推理引擎，自带 CUDA kernel 与 x86/Apple 芯片调优代码

## 适用场景

- 在本机私密运行聊天助手，对话不出电脑
- 给 Claude Code、Continue、Cline 等编码工具接本地/群集模型
- 运行超出单台笔记本容量的 27B–70B 模型
- 把家中或办公室闲置电脑组网共享算力

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L41: chat completions, the Responses API, Anthropic Messages, embeddings,
> L208: - **Peer-to-peer networking on libp2p.** QUIC and TCP, hole punching and
> L214: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 89 --> 107
    line [90, 91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 106]
```

2026-11-21 90 → 2026-12-20 106（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8209c61e0270` · [字段定义](../../DATASET.md)*
