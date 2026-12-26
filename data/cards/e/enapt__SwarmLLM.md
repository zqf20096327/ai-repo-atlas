# enapt/SwarmLLM

⭐ 112 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 组织维护

**在本地与联网设备间分布式运行开源大模型的桌面应用**

Rust 编写的单二进制应用：本地以 ChatGPT 式界面运行 GGUF 开源模型，并可将模型切层分片、通过 libp2p 让多台计算机跨互联网以流水线并行方式共同运行超出单机容量的模型（最高 70B）。同时暴露 OpenAI/Anthropic 兼容 API（localhost:8800），供代码工具、agent 框架接入。提供 Windows/Mac/Linux 安装包、Docker 与 .deb/.rpm，应用可自我更新；宣传点含相对 llama.cpp 的速度数据，需自行验证。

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

- OpenAI 与 Anthropic 兼容 API：chat completions、Responses、Messages、embeddings、tool calls、MCP server
- 基于 libp2p 的无中心 P2P 分层推理，模型按层分片跨机器接力执行
- 基于 Candle 的自有推理引擎，含 CUDA kernel 与 x86/Apple 芯片调优代码
- 单二进制、无 Python 依赖、支持 Docker 与自我更新，界面支持 21 种语言

## 适用场景

- 在个人电脑上离线运行开源模型做私密对话
- 把 Claude Code/Continue/Cline 指向本地 API，用开源模型免按量计费写代码
- 多台设备组网协同运行单机装不下的大模型
- 给 Home Assistant、agent 框架等提供本地 OpenAI/Anthropic 兼容端点

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A ChatGPT-style app for everyone, and an OpenAI- and Anthropic-compatible
> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L202: - **Pipeline-parallel across the internet.** A planner prices the ways to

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e1aa378fa323` · [字段定义](../../DATASET.md)*
