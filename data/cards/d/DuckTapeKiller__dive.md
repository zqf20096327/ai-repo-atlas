# DuckTapeKiller/dive

⭐ 34 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DuckTapeKiller/dive) · 个人维护

**本地优先的多后端 LLM 桌面聊天与 Agent 客户端**

本地优先的桌面应用与 Web UI，通过模式切换接入 LM Studio、Ollama、Pi 编码 Agent、llama-server 及自带 API key 的云模型。内置离线 RAG 引擎：对 Calibre EPUB 与笔记建立 SQLite+向量索引，回答附引用段落；提供原生工具（图书搜索、维基、网页抓取、shell 命令等）、SKILL.md 格式技能加载、MCP 服务器接入与 Node.js 插件机制。需 Node.js 20+ 与至少一个后端；macOS 应用未签名，首次启动需手动放行。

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

- 五种聊天模式（LM Studio/Ollama/Pi/Cloud/llama.cpp），模式间设置互不串扰
- 内置离线 RAG：SQLite+sqlite-vec 向量检索，跨语言提问并附引用段落
- 支持 OpenAI schema 原生工具调用（含 XML 回退）、MCP 服务器与自定义 shell/JS 工具
- 提供 macOS LaunchAgent 后台服务与单文件可执行构建

## 适用场景

- 用本地模型离线聊天并运行 agent 工作流
- 对自己的 Calibre 电子书库提问并获得带引用的回答
- 通过图形界面驱动 Pi 编码 agent 并审批其命令执行
- 用自有 API key 统一管理多家云模型的对话

## 场景标签

`聊天机器人` `RAG` `文档问答` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Dive is a local-first desktop app (and web UI) with a flat, brutalist interface for working with local AI backends, 
> L43: Ollama, LM Studio, and llama.cpp support **native tool calling (OpenAI schema)** with an automatic XML fallback for
> L73: Build a private SQLite index over Calibre EPUB folders and TXT/Markdown notes, then let any mode answer from your o

## 星数曲线

```mermaid
xychart-beta
    title "DuckTapeKiller/dive 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-31"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-01 33 → 2026-12-31 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `21914b61491a` · [字段定义](../../DATASET.md)*
