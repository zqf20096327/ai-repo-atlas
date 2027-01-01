# while-coder/sbot

⭐ 10 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/while-coder/sbot) · [官网](https://while-coder.github.io/sbot/) · 个人维护 · 中文 README

**自托管 AI agent 服务器：多模型、MCP 工具、多渠道接入**

以 Node.js 运行的自托管 agent 服务器，将模型、记忆、工具、渠道、技能做成可组合的模块；支持多 agent 编排（单 agent、ReAct、生成式多模态）、MCP 协议工具、向量长期记忆、知识库 wiki、定时议程与心跳自激活。通过 Web UI 完成全部配置，接入飞书、企微、微信、Slack 等 13 种渠道。提供 npm 全局安装与 Docker 部署两种方式，数据持久化在 ~/.sbot，README 声明无额外系统依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化组合：模型/记忆/工具/渠道/技能独立装配
- 多 agent 编排：ReAct 递归任务分解，agent 可嵌套
- MCP 协议工具接入（stdio/SSE），支持每 agent 与全局服务器
- 向量长期记忆、知识库 wiki 与会话压缩

## 适用场景

- 在自己服务器上搭建接入飞书/微信等渠道的 AI 助手
- 组合多个模型与 MCP 工具构建自动化 agent 工作流
- 为对话助手配置定时提醒与周期性主动任务
- 管理多模型 token 消耗与响应缓存

## 场景标签

`Agent 记忆` `多智能体` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Open-source, self-hosted AI agent framework.** Modular by design: models, memory, tools, and channels are indepen
> L103: - **Multiple LLM providers** — OpenAI, Anthropic Claude, Google Gemini, Ollama, and any OpenAI-compatible API (Azu
> L112: - **MCP tools** — Standard MCP protocol (stdio/SSE), connect to any MCP tool ecosystem; per-agent and global serve

## 星数曲线

```mermaid
xychart-beta
    title "while-coder/sbot 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5878a79257d2` · [字段定义](../../DATASET.md)*
