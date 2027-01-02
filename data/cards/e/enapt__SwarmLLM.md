# enapt/SwarmLLM

⭐ 115 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地运行开源聊天模型，并可跨设备组网分布式推理**

Rust 编写的单二进制应用：既提供 ChatGPT 式聊天界面，又在 localhost:8800 提供 OpenAI/Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、流式、工具调用、MCP server）。模型以 GGUF 分片形式从 Hugging Face 或其他节点获取，基于 libp2p 做节点发现与穿透，采用 pipeline-parallel 与推测解码；内置 Candle 推理引擎与自有 CUDA kernel。提供 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm，应用可自更新。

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

- OpenAI 与 Anthropic 兼容的本地 API（含 embeddings、tool calls、MCP server）
- 模型分片的多机协同运行，单模型最大支持到 70B
- 基于 libp2p 的 P2P 组网，无中心服务器，含 hash 校验分片
- 基于 Candle 的自有推理引擎，附 CPU/Apple 芯片调优

## 适用场景

- 在自己的电脑上私密运行开源聊天模型
- 把 Claude Code、Continue、Cline 等编码工具指向本地开源模型
- 让多台家用/办公设备组网共同运行超出单机容量的模型
- 给家庭、办公室或学校的多台设备提供统一 AI 接口

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L44: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L65: Headless on a server? Run `swarmllm run`, or use Docker.
> L219: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 94 --> 115
    line [95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112, 114, 114]
```

2026-12-04 95 → 2027-01-02 114（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `819aec74c728` · [字段定义](../../DATASET.md)*
