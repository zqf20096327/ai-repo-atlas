# AnnenkovLabs/girl-agent

⭐ 399 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/AnnenkovLabs/girl-agent) · [官网](https://oss.girl-agent.com/) · 组织维护

**有作息、情绪与关系阶段拟人行为的 Telegram AI 女友**

以 Node.js 运行的角色型 AI 伴侣应用：角色拥有日程表、睡眠、情绪、记忆日记与九段关系阶段，会已读不回、打反应、延迟回复，并自带 anti-AI 提示词去除 ChatGPT 式语风。前端为本地浏览器界面，可另接 Telegram——既有 Bot 模式，也有经 MTProto 的真人账号 userbot 模式（在线状态、已读、反应）。支持云 API 密钥、本地 Ollama/LM Studio 及任意 OpenAI/Anthropic 格式端点；许可为 source-available，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 日程/睡眠/情绪驱动的回复时机与内容状态机
- 九段关系阶段与冲突记忆，道歉不自动和解
- MTProto 真人账号模式：在线状态、已读、反应
- 本地数据存储，启动前展示真实模型响应耗时

## 适用场景

- 在 Telegram 上与有状态的 AI 角色长期对话
- 用自己的 Ollama/LM Studio 本地模型跑角色
- Linux 服务器上以 Docker/systemd 部署为常驻服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **ИИ-девушка, которая живёт своей жизнью, а не ждёт твоего сообщения.**
> L53: |**Облако**|Ключ ClaudeHub, OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Grok, Groq, Mistral и других. Лучше вс
> L54: |**Свой компьютер**|Ollama или LM Studio. Если они запущены, girl-agent найдёт их сама. От 4B уже связно, но чем бо

## 星数曲线

```mermaid
xychart-beta
    title "AnnenkovLabs/girl-agent 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 396 --> 402
    line [397, 398, 399, 400, 399, 400, 401, 400, 399, 399]
```

2026-12-04 397 → 2027-01-02 399（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e2f02be3db0c` · [字段定义](../../DATASET.md)*
