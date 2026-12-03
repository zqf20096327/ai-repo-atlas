# waj-1/ai-engine

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/waj-1/ai-engine) · [官网](https://engine-demo.waj.ai) · 个人维护

**自托管智能体平台：AI 助手按描述构建、测试并发布 agent**

自托管的 agent 构建平台：用户用自然语言（聊天/语音/MCP）描述想要的 agent，由 AI 助手完成构建、测试与发布；agent 本身是一行配置（指令、模型、工具、handoff），改动无需重新构建。提供管理门户、admin MCP server、流式 Chat API、OpenAI 兼容接口、语音通话（Gemini Live/Azure Voice Live）、知识库、测试套件与 agent 团队交接。Docker Compose 一键启动，无需模型 key 即可开始，可接本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话/语音/MCP 三种方式构建 agent，无需编写 agent 代码
- 提供 Chat API 与 OpenAI 兼容接口（/v1/chat/completions）
- 测试套件支持 judge model 评分与逐案对比，可接 GitHub Action 回归
- 支持 Ollama 本地模型，无需 API key

## 适用场景

- 快速搭建客服/外呼等语音或聊天 agent
- 让 Claude Code/Cursor 通过 MCP 管理自有 agent 平台
- agent 指令或模型变更前跑测试套件对比效果

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L3: **Describe the agent you want, and an AI assistant builds, tests and ships it. A self-hosted agent platform your ass
> L51: An agent here is a row of configuration: instructions, a model, tools from the
> L57: - **Admin MCP server.** Your AI assistant builds and tests agents at `/mcp`, with the same steps as the portal. Con

## 星数曲线

```mermaid
xychart-beta
    title "waj-1/ai-engine 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9bf7e1718e9b` · [字段定义](../../DATASET.md)*
