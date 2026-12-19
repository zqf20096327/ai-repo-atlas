# MAZHARMIK/python-ai-agent-ollama

⭐ 57 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/MAZHARMIK/python-ai-agent-ollama) · [官网](https://www.youtube.com/watch?v=f0HBW-47wwU&list=PLGSKQmIKK2zQ) · 个人维护

**教学用本地 Python AI agent：对话记忆、系统提示与多步工具调用**

从零用 Python 编写的本地 AI agent，通过 OpenAI 兼容 API 调用 Ollama 运行的模型，无付费 key、不依赖框架。功能包括对话记忆（每轮保存为 JSON、可恢复）、系统提示、流式输出、带步骤上限的多步工具调用，以及从本地文档检索作答并引用来源的 RAG（nomic-embed-text 嵌入 + 余弦相似度 + JSON 向量存储）。另含三个独立的 FastMCP 服务器示例（尚未接入 agent）。配套 YouTube 教程系列逐步构建。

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

- 多步工具调用循环，模型只请求工具，代码执行并设 MAX_STEPS=5 上限
- Agentic RAG：检索由本地 Python 代码完成，答案带来源引用
- 对话按 JSON 文件持久化，支持 /new、/chats、/resume 命令恢复
- 三个独立 FastMCP 服务器暴露相同工具

## 适用场景

- 跟随教程逐步学习 AI agent 的构建原理
- 在本地无付费 key 环境运行带记忆和工具调用的 agent
- 在自有文档上做带引用来源的本地 RAG 问答

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L16: A **local AI agent built from scratch in Python**. It talks to a model running on Ollama through the OpenAI-compati
> L18: It remembers the conversation, **saves every chat to disk so you can resume it later**, follows a system prompt, st

## 星数曲线

```mermaid
xychart-beta
    title "MAZHARMIK/python-ai-agent-ollama 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 46 --> 58
    line [47, 49, 50, 51, 52, 53, 55, 57]
```

2026-11-20 47 → 2026-12-19 57（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0bd28cdb7a35` · [字段定义](../../DATASET.md)*
