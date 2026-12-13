# arrase/ollama-agent

⭐ 32 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/arrase/ollama-agent) · [官网](https://arrase.github.io/ollama-agent/) · 个人维护

**基于 Ollama 本地模型的通用命令行 AI Agent**

运行于本地硬件的通用型 AI 助手，通过 Ollama 原生 API 与本地模型交互，提供 CLI 与基于 Textual/Rich 的交互式 REPL。机制包括：系统提示词为可编辑的 Jinja2 模板、自动检测模型上下文容量与采样参数、上下文自动压缩、工具操作人工确认（含 YOLO/Stealth 模式）、@-mention 文件注入、跨会话记忆、本地 RAG（Qdrant）、MCP 扩展与子代理。要求 Python 3.11+ 与本地运行的 Ollama，通过 pipx 或 pip 从源码仓库安装。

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

- 系统提示词为可编辑 Jinja2 模板，支持运行时重置
- 读取 GGUF 元数据与 Modelfile 自动配置上下文与采样参数
- 支持 MCP 工具扩展、子代理与本地 RAG（Qdrant）
- 15 种内置界面语言并自动检测系统 locale

## 适用场景

- 在本地与 Ollama 模型进行命令行 agent 对话与任务自动化
- 自定义系统提示词打造研究分析/系统管理/写作等专属 agent
- 为本地文档构建 RAG 知识库并检索问答
- 通过 MCP 接入外部工具并配置子代理

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L30: **Ollama Agent** is an autonomous, local-first AI assistant that runs entirely on your hardware through Ollama. It'
> L65: Most agents treat Ollama as a dumb OpenAI-compatible proxy. They send requests to `/v1/chat/completions`, cross the
> L80: - **Ollama** running locally (or reachable via network)

## 星数曲线

```mermaid
xychart-beta
    title "arrase/ollama-agent 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 32, 31, 32, 32]
```

2026-11-14 31 → 2026-12-13 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `868bc746e094` · [字段定义](../../DATASET.md)*
