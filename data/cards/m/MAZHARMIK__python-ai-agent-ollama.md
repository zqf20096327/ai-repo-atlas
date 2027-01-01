# MAZHARMIK/python-ai-agent-ollama

⭐ 62 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MAZHARMIK/python-ai-agent-ollama) · [官网](https://www.youtube.com/watch?v=f0HBW-47wwU&list=PLGSKQmIKK2zQ) · 个人维护

**Python 从零实现的本地 AI agent：记忆、工具调用与 RAG**

作者以教学配套项目形式从零编写的本地 AI agent：通过 OpenAI 兼容 API 连接 Ollama 上的 Qwen3 模型，无付费密钥、无 agent 框架。实现对话历史持久化（JSON 文件）、SQLite 长期记忆（模型经 remember_fact 工具自主决定保存）、流式输出、带步骤上限的多步工具调用、本地函数与 MCP 服务器工具的混合路由，以及带引用的 RAG 问答。面向跟随其 YouTube 课程学习的开发者，项目随课程连载持续演进。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地函数与 MCP 服务器工具的混合路由，模型无感知差异
- SQLite 长期记忆由模型经工具自主决定保存内容
- 带引用的 Agentic RAG，模型不直接接触向量库
- 对话历史按轮次保存为 JSON，可跨重启续聊

## 适用场景

- 跟随视频课程逐步学习 agent 的记忆、工具调用与 RAG 机制
- 本地运行一个免 API 密钥的命令行 AI 助手
- 参考其同步/异步桥接实现 MCP 客户端
- 借鉴其 FastMCP 独立服务器示例构建自己的工具服务

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L16: A **local AI agent built from scratch in Python**. It talks to a model running on Ollama through the OpenAI-compati
> L18: It remembers the conversation, **saves every chat to disk so you can resume it later**, follows a system prompt, st
> L27: > 🌱 **Work in progress:** This project keeps evolving as the Advanced AI playlist moves ahead. RAG, saved chats, lo

## 星数曲线

```mermaid
xychart-beta
    title "MAZHARMIK/python-ai-agent-ollama 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 50 --> 63
    line [51, 52, 53, 55, 57, 58, 60, 61, 62, 62]
```

2026-12-03 51 → 2027-01-01 62（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c3b161c59020` · [字段定义](../../DATASET.md)*
