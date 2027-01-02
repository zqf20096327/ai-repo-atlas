# DuckTapeKiller/dive

⭐ 34 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DuckTapeKiller/dive) · 个人维护

**本地优先桌面客户端：接入多个本地/云端 LLM 后端**

本地优先的桌面应用与 Web UI，提供五种聊天模式（LM Studio、Ollama、Pi、Cloud、llama.cpp），各模式的对话、工具、技能与数据库设置相互隔离。内置工具集（书籍检索、维基、朗读、shell 命令等）、SKILL.md 格式技能加载、MCP 服务器接入，以及基于 SQLite+sqlite-vec 的本地书库 RAG 索引（语义+词索引混合检索，引用编号来源）。安装需 Node.js 20+ 与至少一个模型后端；提供 macOS LaunchAgent 后台服务方式。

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

- 五种模式切换：LM Studio / Ollama / Pi / Cloud / llama.cpp，各模式配置互不干扰
- 内置 SQLite + sqlite-vec 本地书库 RAG，跨语言检索与编号来源引用
- 原生工具调用（OpenAI schema）加 XML 回退，支持 MCP 服务器与自定义 shell/JS 工具
- Qwen3-TTS 本地朗读功能，支持 Word/PDF/EPUB 等文档格式

## 适用场景

- 在单一桌面界面管理多个本地模型后端的日常对话
- 为自己的 Calibre 电子书库建本地索引并引用式问答
- 通过 MCP 与 SKILL.md 技能扩展 agent 工作流
- macOS 上以后台服务常驻方式向其他应用提供 llama-server

## 场景标签

`聊天机器人` `RAG` `文档问答` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: ## A Local-First Chat & Agent Interface for LM Studio, Ollama, Pi, llama.cpp, and Cloud Models
> L9: Dive is a local-first desktop app (and web UI) with a flat, brutalist interface for working with local AI backends, 
> L44: Ollama, LM Studio, and llama.cpp support **native tool calling (OpenAI schema)** with an automatic XML fallback for

## 星数曲线

```mermaid
xychart-beta
    title "DuckTapeKiller/dive 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-03 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d7bb2bf8da83` · [字段定义](../../DATASET.md)*
