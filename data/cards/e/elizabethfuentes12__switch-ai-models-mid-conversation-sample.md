# elizabethfuentes12/switch-ai-models-mid-conversation-sample

⭐ 15 · Python · MIT-0 · 推送 2026-12-29 · [GitHub](https://github.com/elizabethfuentes12/switch-ai-models-mid-conversation-sample) · 个人维护

**演示同一 Agent 会话中逐轮切换模型提供方的示例项目**

基于 Strands Agents 框架的示例项目：一个 harness Agent 通过 ModelRouter 在每轮对话中使用用户指定的模型，并在切换时保留完整会话历史。已测试 OpenAI、Anthropic、Amazon Bedrock 与 Ollama，其他 LiteLLM 支持的提供方以一行白名单配置接入。包含三种模式（Toolbox/Builder/SDK）、工具/技能/MCP 服务器以文件方式扩展的 pack 机制，以及本地 FastAPI 容器、AWS Lambda、AgentCore Runtime 三类部署。README 声明这是演示，非生产产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ModelRouter 每轮切换模型且保留会话上下文
- Toolbox/Builder/SDK 三种 Agent 模式对比
- 通过 @tool 文件、SKILL.md、mcp.json 以纯文件方式扩展工具
- 本地容器、AWS Lambda、AgentCore Runtime 多种部署方式

## 适用场景

- 观察不同模型在同一对话上下文中的回答表现
- 为 Strands Agents 添加自定义工具、技能与 MCP 服务器
- 在本地笔记本或 AWS 上部署一个可切换模型的 Agent

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Switching an AI agent from one model provider to another usually means a new session and a lost conversation. This s
> L22: One Strands agent reached from a browser through a laptop FastAPI server, AWS Lambda MicroVMs, AWS Lambda or AgentC

## 星数曲线

```mermaid
xychart-beta
    title "elizabethfuentes12/switch-ai-models-mid-conversation-sample 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-30 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d9ad932cbc30` · [字段定义](../../DATASET.md)*
