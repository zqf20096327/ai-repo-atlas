# iammrduncan/fxbot

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/iammrduncan/fxbot) · [官网](https://fxbot.sh) · 个人维护

**自托管的个人 AI 助手平台：多个 bot 各自记忆并定时执行任务**

fxbot 是一个开源自托管平台，用户可在自己机器上运行多个 AI 助手 bot：每个 bot 具备聊天、持久记忆、独立沙盒电脑与定时任务（routines）能力。模型侧支持账号登录（ChatGPT、Grok、OpenRouter 等）、API key 接入约 30 个服务，或经 Ollama/LM Studio 使用本地模型。架构为 Node 服务器加 Postgres（含 pgvector），浏览器与手机 PWA 作为 UI，核心功能小而插件化（MCP 工具、子代理、聊天室、插件目录等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 bot 架构：每个 bot 可绑定不同模型，具备记忆、历史搜索与定时任务
- 支持账号登录与 API key 两种方式接入约 30 个服务商，或本地模型（Ollama/LM Studio）
- 插件系统：MCP 服务器、Agent 电脑、子代理、聊天室、Mermaid 图等按需添加
- 手机端通过 PWA 与 WebRTC Web pairing 访问，无需 VPN

## 适用场景

- 在自己机器上搭建多个不同模型的个人 AI 助手
- 让 bot 按计划定时执行任务并汇报到聊天
- 通过 MCP 服务器与插件扩展 bot 的工具能力
- 在手机上远程访问家中的 fxbot

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: fxbot is AI assistants that do real work, built your way. Each one chats, remembers, works on a computer of its own,
> L7: - **Any model.** Sign in with ChatGPT, Grok, or OpenRouter, add a key for Claude, Gemini, or about 30 others, or run
> L28: Records live in Postgres, and so do libfx's sessions, each chat's. No Next.js, and no Vercel AI SDK. The packages r

## 星数曲线

```mermaid
xychart-beta
    title "iammrduncan/fxbot 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 43
    line [17, 18, 19, 26, 27, 29, 30, 38, 39, 40, 41, 41]
```

2026-11-24 17 → 2026-12-23 41（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d2565c7f759b` · [字段定义](../../DATASET.md)*
