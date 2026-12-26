# ZM-BAD/DAG-chat

⭐ 76 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZM-BAD/DAG-chat) · 个人维护 · 中文 README

**以 DAG 图结构组织分支与合并对话的 LLM 聊天应用**

一个 Web 端 LLM 对话应用，将对话组织为有向无环图：每条消息是节点，用户可在任意回答上分叉新路径，也可将多个回答合并为一个问题的上下文，支持路径即时切换且不删除任何分支。通过统一接口切换 GLM、Kimi、Qwen、DeepSeek、MiniMax 等模型，支持 Ollama 本地运行（自动检测已装模型、无需 API key）、深度思考模式、流式输出、Markdown/LaTeX 渲染与中英双语。后端 FastAPI/uv，前端 React 19 + Vite，依赖 MySQL 与 MongoDB，提供 Docker Compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话以有向无环图组织：分支、合并、多路径并行探索
- 多模型统一接口切换与多模型输出对比
- Ollama 本地模型自动检测，无需 API key 即可使用
- 流式响应、深度思考过程展示、Markdown/LaTeX 渲染与中英 i18n

## 适用场景

- 对同一个问题探索多个提问角度并保留全部路径
- 把多个回答合并为上下文做对比分析
- 无 API key 环境下用 Ollama 本地模型聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: *DAG-chat is a web-based LLM conversation application that organizes dialogues as Directed Acyclic Graphs — enablin
> L33: - **DAG Conversation Structure** — Branch and merge conversations freely. Every response is a node; every question 
> L34: - **Multi-LLM Support** — Seamlessly switch between GLM, Kimi, Qwen, DeepSeek, MiniMax, and more through a unified 

## 星数曲线

```mermaid
xychart-beta
    title "ZM-BAD/DAG-chat 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-11-27 75 → 2026-12-26 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c4266a4a7a21` · [字段定义](../../DATASET.md)*
