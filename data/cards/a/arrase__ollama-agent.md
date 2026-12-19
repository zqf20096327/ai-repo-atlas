# arrase/ollama-agent

⭐ 32 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/arrase/ollama-agent) · [官网](https://arrase.github.io/ollama-agent/) · 个人维护

**本地运行的通用 AI 代理命令行客户端，通过 Ollama 与本地模型交互**

一个在终端运行的 CLI 与 REPL 工具，通过 Ollama 原生 API 调用本地模型执行通用代理任务：研究写作、文件管理、文档分析、工作流自动化、RAG 查询等。系统提示词为磁盘上的 Jinja2 模板，用户可编辑重定义代理行为；内置 15 种语言界面、上下文窗口自动检测与 85% 容量自动压缩、敏感操作的键盘认证（HITL/YOLO 模式）、本地 RAG（Qdrant + BM25 混合检索）、MCP 工具接入与子代理配置。依赖 Python 3.11+ 与本地运行的 Ollama 及支持工具调用的模型。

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

- 直接调用 Ollama 原生 API，从 GGUF 元数据自动检测上下文容量并动态设置 num_ctx
- 系统提示词为可编辑的 Jinja2 模板，代理角色由用户定义
- 本地 RAG 引擎：Qdrant 混合检索（稠密 + BM25 RRF）、PDF 原生摄取、SHA-256 增量索引
- HITL 工具审批面板、YOLO 自主模式、Stealth 免记录模式与 MCP/子代理扩展

## 适用场景

- 在本地终端用 Ollama 模型运行研究分析、文件整理等代理任务
- 编辑提示词模板定制专属代理角色（运维、写作、助理等）
- 对本地 PDF 文档建立 RAG 索引并查询
- 通过 MCP 接入外部工具并配置专用子代理

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: **Ollama Agent** is an autonomous, local-first AI assistant that runs entirely on your hardware through Ollama. It'
> L65: Most agents treat Ollama as a dumb OpenAI-compatible proxy. They send requests to `/v1/chat/completions`, cross the

## 星数曲线

```mermaid
xychart-beta
    title "arrase/ollama-agent 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-19"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 32, 31, 32, 32]
```

2026-11-20 31 → 2026-12-19 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c5ff8c0ec22` · [字段定义](../../DATASET.md)*
