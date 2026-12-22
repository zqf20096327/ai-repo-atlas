# enapt/SwarmLLM

⭐ 109 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/enapt/SwarmLLM) · [官网](https://enapt.github.io/SwarmLLM/) · 个人维护

**在本地电脑运行开源大模型的聊天应用与分布式推理 API 服务器**

以单二进制形式分发：既提供浏览器聊天界面，又在本机开放 localhost:8800 的 OpenAI 与 Anthropic 兼容 API（chat completions、Responses、Messages、embeddings、工具调用、MCP server），供代码助手与 agent 框架接入。基于自研 Candle 推理引擎与 CUDA 内核，README 给出对 llama.cpp 的 tokens/s 数据。分布式机制：通过 libp2p 将 GGUF 模型按层切分到多台电脑做 pipeline 并行，含投机解码、哈希校验、无中心服务器；支持 Docker、.deb/.rpm 与无界面 `swarmllm run`。提供 21 种语言界面，可更新自身，不要求账号。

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

- 本地运行开源模型并提供 OpenAI/Anthropic 兼容 API（含 MCP server）
- 多台电脑经 libp2p 协作运行单机装不下的模型（至 70B）
- 自研 Candle 推理引擎，自带 CUDA 内核与 x86/Apple 处理器优化
- 单二进制分发，覆盖 Windows/Mac/Linux，可自动更新，界面支持 21 种语言

## 适用场景

- 在本地电脑运行 Llama/Qwen/Gemma 等开源模型聊天
- 把 Claude Code、Continue、Cline 等编码工具指向本地 API 使用开源模型
- 与朋友/局域网电脑组成 swarm 运行单机装不下的模型
- 家庭或办公室多台电脑共享一个本地 AI 入口

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L40: **Building something?** The same install is a drop-in API on `localhost:8800`:
> L177: An AI model is built from a stack of layers. SwarmLLM cuts a model into parts,
> L216: - **One binary, no runtime.** No Python, no services to install: the app,

## 星数曲线

```mermaid
xychart-beta
    title "enapt/SwarmLLM 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 90 --> 110
    line [91, 93, 94, 95, 96, 98, 97, 98, 99, 100, 101, 102, 103, 106, 109, 109]
```

2026-11-23 91 → 2026-12-22 109（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `511e0f7ee935` · [字段定义](../../DATASET.md)*
