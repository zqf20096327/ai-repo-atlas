# ssl/ezAI

⭐ 4 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ssl/ezAI) · 个人维护

**多账号聚合的本地 AI 聊天与代码 Agent 客户端**

ezAI 是一个本地优先的 AI 客户端应用：将 Claude、ChatGPT、Google 订阅账号、多家 API key（Anthropic、OpenAI、OpenRouter、DeepSeek、Groq、Mistral、xAI、Gemini、Together 等）及 Ollama/LM Studio/vLLM 本地模型集中在一处管理。提供聊天与代码 Agent 两种会话（后者可读写文件、执行命令、浏览网页并需用户批准），支持账号/模型间转移对话、共享记忆、自定义 Skills、MCP 服务器、定时后台任务、每账号 token 用量统计。会话与密钥留存本机，无托管服务与遥测；可经私有网络从手机访问同一实例。需 macOS/Linux（Windows 走 WSL2）与 Node.js 24.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订阅账号、API key 与 Ollama/LM Studio/vLLM 本地模型集中接入
- 代码 Agent 读写文件、执行命令、浏览网页且需用户批准
- 触达限额时将对话转移到其他账号或模型继续
- 本地优先：会话、文件与密钥留在本机，无托管服务与遥测

## 适用场景

- 把多个 Claude/ChatGPT 订阅和 API key 统一到一个客户端管理
- 断网或隐私场景下用本地模型继续对话
- 在手机上通过私有网络访问家中电脑上的会话
- 让带审批的代码 Agent 修改本地项目文件

## 场景标签

`聊天机器人` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: * **Every account in one place.** Claude, ChatGPT and Google subscriptions, pay-per-token API keys (Anthropic, Open
> L18: * **Chat or Code.** Chat talks to the model directly. Code is an agent that reads and edits files, runs commands an
> L26: * **Local first.** Sessions, files and keys stay on your machine. No hosted service, no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "ssl/ezAI 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3e93ff941ad3` · [字段定义](../../DATASET.md)*
