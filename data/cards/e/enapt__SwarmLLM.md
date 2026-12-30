# enapt/SwarmLLM

⭐ 114 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**本地+P2P 分布式运行开源 LLM 的桌面应用与兼容 API 服务**

Rust 编写的单二进制应用：在本地运行 GGUF 开源模型（Llama、Qwen、Gemma、Mistral 等），并提供 OpenAI/Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、tool calls、MCP server）。当模型超出单机容量时，通过 libp2p 的 pipeline-parallel 方式让多台互联网计算机各持模型分段接力推理，最高支持 70B。模型经 Hugging Face 分片下载并做哈希校验，应用自动更新，含浏览器聊天界面与 Dashboard。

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

- OpenAI/Anthropic 兼容 API（localhost:8800），支持 embeddings、tool calls、JSON schema 与 MCP server
- libp2p P2P 网络（QUIC/TCP、hole punching、Kademlia 索引）实现跨机器模型分段接力推理
- 基于 Candle 的自研推理引擎，含 CUDA kernel 与 speculate 解码加速
- 提供 Windows/Mac/Linux 安装包、Docker、.deb/.rpm 与无头模式 swamllm run

## 适用场景

- 在本地离线运行聊天模型做私人助手，对话不出本机
- 把 Claude Code、Continue、Cline 等编码工具指向本地 API 免按 token 计费
- 多台设备组网共同运行单机装不下的大参数模型
- 家庭/办公室/学校多台电脑组成一个推理群组（Private Mode）

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L42: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L63: Headless on a server? Run `swarmllm run`, or use Docker.
> L217: - **Its own inference engine.** Built on Candle with CUDA kernels of our own

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 92 --> 116
    line [94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 112, 114, 114]
```

2026-12-01 94 → 2026-12-30 114（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e5efe69e16bc` · [字段定义](../../DATASET.md)*
