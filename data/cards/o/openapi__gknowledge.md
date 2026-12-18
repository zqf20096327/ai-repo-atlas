# openapi/gknowledge

⭐ 33 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/openapi/gknowledge) · [官网](https://openapi.github.io/gknowledge) · 组织维护 · 中文 README

**GNOME 原生知识工作站：把文档变成 LLM 维护的知识库**

GTK 4/Libadwaita 桌面应用，实现 Karpathy 的 LLM Wiki 模式：用户放入文档，应用通过 ingest 操作把来源抽取为带出处记录的 Markdown wiki（含 [[wikilinks]]、index.md、log.md），query 操作基于词法检索加图扩展回答问题并附引用，不确定内容进入人工审核队列。默认离线启发式引擎无需 API key，也可接入 ChatGPT 登录、Ollama 或任意 OpenAI 兼容端点。内置 MCP 服务器供 Claude Code/Codex/Cursor 等代理读写同一 wiki。数据为纯 Markdown 加 SQLite 索引，Obsidian 兼容。仅提供 Linux（Ubuntu 24.04+/Debian 13+）打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两步 ingest 带出处记录：每个生成页面记录来源，回答附引用
- 默认离线启发式引擎，无需账号与 API key
- 内置 MCP 服务器（search/read/ask/add_source 等工具）供外部代理读写 wiki
- 纯 Markdown + YAML frontmatter + SQLite 索引，Obsidian 兼容

## 适用场景

- 把一批论文或文档沉淀为持续维护、互相链接的个人 wiki
- 对本地笔记提问并获得带引用的回答
- 让 Claude Code/Codex 等 agent 通过 MCP 检索和扩充知识库
- Obsidian 用户接管自动生成与去重的 wiki 页面

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6:  Drop in your documents. Get a linked wiki that an LLM keeps up to date.
> L72: - **Works with no account.** A built-in heuristic engine ingests and answers offline. Add a model when you want bet
> L93: In April 2026 Andrej Karpathy described the LLM Wiki pattern: instead of re-reading raw documents on every question

## 星数曲线

```mermaid
xychart-beta
    title "openapi/gknowledge 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-19 29 → 2026-12-18 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fbc3b3f41e7f` · [字段定义](../../DATASET.md)*
