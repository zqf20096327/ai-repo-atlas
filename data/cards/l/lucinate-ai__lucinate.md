# lucinate-ai/lucinate

⭐ 14 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lucinate-ai/lucinate) · [官网](https://lucinate.ai) · 组织维护

**终端原生的 AI 聊天客户端：连接 OpenClaw/Hermes/Ollama 等后端对话**

基于终端 TUI 的聊天客户端，不提供模型本身，负责连接后端并呈现对话：支持 OpenClaw 网关（WebSocket + Ed25519 设备配对）、Hermes Agent 网关以及任意 OpenAI 兼容的 /v1/chat/completions 端点。提供流式响应、markdown 渲染、多 agent 管理、会话历史、消息队列、本地/远程 shell 命令（!/!!）、多步 routine 重放、Hermes 群聊房间（2-6 个 profile、最多 3 轮）等功能。安装覆盖 macOS/Linux/Windows，含 Homebrew、安装脚本与 Go 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种连接类型：OpenClaw 网关、Hermes 网关、任意 OpenAI 兼容端点
- 工具调用卡片、token 统计与思考级别控制（OpenClaw）
- 本地 agent skills（~/.agents/skills/）与多步 routine 重放
- Hermes 托管群聊房间及可脚本化的 rooms 命令集

## 适用场景

- 在终端里连接本地 Ollama/vLLM 端点进行流式对话
- 通过 OpenClaw 网关管理并与多个 agent 聊天
- 用 Hermes 房间让多个 profile 进行有界的多轮讨论
- 把重复的提示序列保存为 routine 一键重放

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  lucinate — the terminal-native AI chat client
> L15: - **Multiple backends** — connect to an OpenClaw gateway, a Hermes Agent profile, or any OpenAI-compatible endpoint
> L74: - **OpenAI-compatible** — Ollama, vLLM, LM Studio, llamafile, OpenAI - connect to any `/v1/chat/completions` endpoi

## 星数曲线

```mermaid
xychart-beta
    title "lucinate-ai/lucinate 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `67c183bb2cc9` · [字段定义](../../DATASET.md)*
