# MAZHARMIK/python-ai-agent-ollama

⭐ 49 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/MAZHARMIK/python-ai-agent-ollama) · [官网](https://www.youtube.com/watch?v=f0HBW-47wwU&list=PLGSKQmIKK2zQ) · 个人维护

**从零用 Python 写的本地 AI agent 教学项目，配合 Ollama 运行**

配套 YouTube「Advanced AI」系列逐步构建的教学项目：通过 OpenAI 兼容 API 连接本地 Ollama 模型，不依赖框架、无需付费 key。实现对话记忆（每次调用发送完整历史）、聊天以 JSON 文件持久化并可恢复、系统提示词、流式输出、JSON schema 描述的多步工具调用（步数上限 MAX_STEPS=5），以及代理式 RAG：模型决定何时检索，由 Python 代码做向量匹配并返回带来源引用的答案。README 标注为进行中项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多步工具调用循环：模型只发起工具请求，代码执行后回传结果
- Agentic RAG：本地知识库检索带来源引用的回答，向量存 JSON 文件
- 聊天按回合持久化为 JSON，可跨会话恢复
- 流式输出与 Ctrl+C 中断保留部分回复

## 适用场景

- 跟视频教程一步步理解 agent、RAG 与工具调用原理
- 在本地无付费 API key 的环境下运行一个带记忆与工具的对话代理
- 参考其 RAG 实现接入自己的 .txt 文档知识库

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L11: |YouTube **AI Fundamentals**|Tokens, embeddings, vector databases and RAG. Watch this first if the basics are new t
> L12: |YouTube **Advanced AI**|This project, built step by step|
> L16: A **local AI agent built from scratch in Python**. It talks to a model running on Ollama through the OpenAI-compati

## 星数曲线

```mermaid
xychart-beta
    title "MAZHARMIK/python-ai-agent-ollama 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-21", "2026-12-01"]
    y-axis "stars" 27 --> 51
    line [34, 36, 37, 29, 40, 41, 42, 43, 45, 46, 47, 49, 49]
```

2026-10-29 34 → 2026-12-01 49（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `ea57ba231713` · [字段定义](../../DATASET.md)*
