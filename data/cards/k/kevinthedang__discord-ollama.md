# kevinthedang/discord-ollama

⭐ 196 · TypeScript · CC-BY-4.0 · 推送 2026-12-04 · [GitHub](https://github.com/kevinthedang/discord-ollama) · 组织维护

**在 Discord 中调用本地 Ollama 模型对话的机器人**

一个 Discord 机器人，让用户在 Discord 内直接与本地托管的 Ollama 语言模型交互。支持模型管理、流式输出、会话历史、私有线程以及可配置的服务器控制。由于 Ollama 在本地运行，用户保留对模型与数据的控制权。需要配置 .env 中的机器人 token 与 LLM 端点，运行依赖 NodeJS LTS 与 npm 10.9.0 以上，支持 Docker 部署到服务器或本地机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Discord 中通过斜杠命令与本地 Ollama 模型对话
- 支持模型管理、流式响应与会话历史
- 支持 Docker 部署，用户可托管或创建自己的模型
- 数据与模型保留在本地控制

## 适用场景

- 在 Discord 服务器中搭建本地托管的 AI 聊天助手
- 为社区提供私有线程式的模型对话
- 自托管场景下控制模型与数据

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: Discord Ollama is a Discord bot that lets users interact with locally hosted
> L11: Ollama language models directly from Discord.
> L13: The bot supports model management, streamed responses, conversation history,
> L14: private threads, and configurable server controls. Because Ollama runs locally,

## 星数曲线

```mermaid
xychart-beta
    title "kevinthedang/discord-ollama 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 195 --> 199
    line [196, 197, 198, 197, 196, 196]
```

2026-11-13 196 → 2026-12-12 196（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `12c21a1b8085` · [字段定义](../../DATASET.md)*
