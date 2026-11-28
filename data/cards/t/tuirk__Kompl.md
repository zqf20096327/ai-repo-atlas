# tuirk/Kompl

⭐ 93 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/tuirk/Kompl) · [官网](https://kompl.wiki) · 个人维护

**自托管 LLM-wiki：把保存的内容编译成带引用的 wiki 并经 MCP 供 agent 查询**

Kompl 是一个自维护的个人知识库：保存链接、PDF、推文线程、YouTube 视频或书签导出后，先用本地 NLP 抽取实体、关键短语与 TF-IDF，再由一次 LLM 调用抽取实体、声明与矛盾，并生成/改写相互链接的 wiki 页面；新来源会更新受影响的既有页面，争议声明与编号引用随页记录。自带 MCP server（search_wiki、research_topic 等 8 个工具）供 Claude Code、Cursor 等 agent 读取，也提供 HTTP API。通过 Docker Compose + CLI 运行，需 Firecrawl 与 DeepSeek/Gemini API key；单租户无多用户鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保存时编译：新来源自动改写受影响的 wiki 页面
- 编号引用溯源，争议声明记录双方出处
- 内置 MCP server，供 Claude Code/Cursor 等 agent 查询 wiki
- 本地 NLP 先行，LLM 仅负责页面撰写，带每日消费上限

## 适用场景

- 把散落的链接、PDF、视频整理成自动维护的个人 wiki
- 让已有的 AI agent 通过 MCP 检索自己积累的知识库
- 跟踪不同来源间的观点分歧与声明变化

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L33: - **Answers through the agent you already use.** Claude Code, Claude Desktop,
> L53:     A["Save a source<br/>URL · file · thread · video · bookmarks"] --> B["Local NLP<br/>entities · keyphrases · TF-
> L130: Kompl has no built-in chat. Your agent asks the questions and Kompl serves the

## 星数曲线

```mermaid
xychart-beta
    title "tuirk/Kompl 星数(近 13 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 78 --> 94
    line [79, 80, 81, 82, 79, 83, 84, 85, 88, 89, 91, 92, 93]
```

2026-10-26 79 → 2026-11-28 93（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `224a6b4d1fea` · [字段定义](../../DATASET.md)*
