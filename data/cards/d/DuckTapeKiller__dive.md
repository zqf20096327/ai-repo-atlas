# DuckTapeKiller/dive

⭐ 34 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DuckTapeKiller/dive) · 个人维护

**连接本地与云端 LLM 后端的桌面聊天与 Agent 客户端**

本地优先的桌面应用与 Web UI，支持五种聊天模式：LM Studio、Ollama、Pi coding-agent、llama.cpp 与自有 API key 的云端模型。提供离线 RAG 库（对 Calibre EPUB 与笔记建 SQLite+向量索引、混合检索、跨语言提问）、MCP 服务器接入、SKILL.md 格式的自定义技能、内置工具（书籍搜索、网页抓取、shell 命令等）与 macOS LaunchAgent 常驻服务。需要 Node.js 20+ 及至少一个后端。安装方式为 npm 源码运行或构建桌面应用。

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

- 五种模式切换：LM Studio / Ollama / Pi / Cloud / llama.cpp，各模式设置隔离
- 内置 SQLite 3 与 sqlite-vec 的离线 RAG：本地嵌入模型混合检索，零额外安装
- 支持 MCP 服务器、SKILL.md 技能文件夹与自定义 shell/JS 工具
- Pi 模式镜像终端体验：子 agent 实时面板与权限审计对话框

## 适用场景

- 离线管理并对话本地大模型，构建私有书库问答
- 用一套界面统一接入 LM Studio、Ollama、llama.cpp 等多种后端
- 把 llama.cpp 配置为开机自启的后台模型服务
- 给 coding agent 配置技能与 MCP 工具并逐条审批命令执行

## 场景标签

`聊天机器人` `RAG` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: ## A Local-First Chat & Agent Interface for LM Studio, Ollama, Pi, llama.cpp, and Cloud Models
> L9: Dive is a local-first desktop app (and web UI) with a flat, brutalist interface for working with local AI backends, 
> L84: 2. **At least one backend**: Ollama, LM Studio, `llama-server`, the `pi` CLI, or a cloud API key (OpenAI / Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "DuckTapeKiller/dive 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-26"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-27 32 → 2026-12-26 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `055106506a4a` · [字段定义](../../DATASET.md)*
