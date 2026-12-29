# MAZHARMIK/python-ai-agent-ollama

⭐ 60 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MAZHARMIK/python-ai-agent-ollama) · [官网](https://www.youtube.com/watch?v=f0HBW-47wwU&list=PLGSKQmIKK2zQ) · 个人维护

**本地 AI agent 教学项目：Python 从零实现，接 Ollama 模型**

用 Python 从零构建的本地 AI agent，通过 OpenAI 兼容 API 连接 Ollama 上运行的模型，不依赖付费 API key 和现成框架。实现对话记忆、聊天落盘续接、系统提示词、流式输出、多步工具调用（本地函数与 FastMCP 服务器混合路由，步数上限 MAX_STEPS=5），并含 Agentic RAG：分块嵌入存入 vector_store.json，仅依据检索结果作答并标注来源。作为 codestorywithMIK「Advanced AI」视频系列的配套项目，随播放列表持续演进，行为在 Mac、Python 3.14、fastmcp 4.2.6 下测试。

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

- 混合工具路由：本地 Python 函数与 MCP 服务器工具统一调度，模型无感知
- Agentic RAG：分块携带 source/chunk_id 元数据，回答附来源引用
- 聊天按轮次保存为 JSON 文件，支持断点续聊与临时文件安全写入
- 流式输出中拼接分块到达的工具调用请求

## 适用场景

- 跟着视频系列一步步学习 agent 的内部实现原理
- 在本地无付费 key 环境下跑通带记忆和工具调用的对话 agent
- 参考其 MCP 客户端与同步/异步桥接的写法
- 复用其带来源引用的文档问答（RAG）实现

## 场景标签

`RAG` `文档问答` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L16: A **local AI agent built from scratch in Python**. It talks to a model running on Ollama through the OpenAI-compati
> L18: It remembers the conversation, **saves every chat to disk so you can resume it later**, follows a system prompt, st

## 星数曲线

```mermaid
xychart-beta
    title "MAZHARMIK/python-ai-agent-ollama 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 48 --> 61
    line [49, 50, 51, 52, 53, 55, 57, 58, 60, 60]
```

2026-11-30 49 → 2026-12-29 60（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `86ba2c27bcba` · [字段定义](../../DATASET.md)*
