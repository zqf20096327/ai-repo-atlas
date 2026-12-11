# DuckTapeKiller/dive

⭐ 34 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/DuckTapeKiller/dive) · 个人维护

**本地优先的多后端桌面聊天与 Agent 客户端，带离线 RAG 书库检索**

以 Electron/Web 形式运行的本地优先客户端，可在 LM Studio、Ollama、Pi CLI、llama.cpp 与自有云 API key 五种模式间切换，各模式的会话、工具与配置相互隔离。内置书签式工具集（图书检索、维基/大英百科抓取、网页搜索、shell 命令等），支持 OpenAI schema 的原生工具调用与 MCP 服务器接入，可加载 SKILL.md 格式的技能文件夹。本地库功能基于捆绑的 SQLite CLI 与 sqlite-vec 扩展，对 Calibre EPUB 与 TXT/Markdown 建立向量+关键词混合索引，回答附引文出处。macOS 应用未签名，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种后端模式切换，模式级配置隔离
- 捆绑 SQLite 3.53.3 CLI 与 sqlite-vec v0.1.9，向量检索开箱即用
- 支持 MCP 服务器与 SKILL.md 格式 Agent Skills
- 内置 llama-server 启停与后台服务化配置教程

## 适用场景

- 本地离线环境下与多种模型后端对话和执行 Agent 任务
- 对 Calibre 电子书库建立私有索引并带引文提问
- 接入 MCP 服务器与自定义工具扩展模型能力
- 将 llama-server 配置为随登录启动的后台推理服务

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L9: Dive is a local-first desktop app (and web UI) with a flat, brutalist interface for working with local AI backends, 
> L34: - **Chat**: streaming responses; reasoning models get a collapsible **Thinking** box; agent runs show a **step time
> L73: Build a private SQLite index over Calibre EPUB folders and TXT/Markdown notes, then let any mode answer from your o

## 星数曲线

```mermaid
xychart-beta
    title "DuckTapeKiller/dive 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-11"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 33, 34, 34]
```

2026-11-12 30 → 2026-12-11 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ec2c5ceaedd8` · [字段定义](../../DATASET.md)*
