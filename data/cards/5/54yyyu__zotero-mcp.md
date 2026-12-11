# 54yyyu/zotero-mcp

⭐ 6,373 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/54yyyu/zotero-mcp) · [官网](https://stevenyuyy.com/zotero-mcp/) · 个人维护

**把 Zotero 文献库接入 Claude/ChatGPT 等 AI 助手的 MCP 服务**

通过 Model Context Protocol 将 Zotero 研究文献库接入 AI 助手，提供三种使用路径：面向 Claude Desktop/ChatGPT 等无 shell 客户端的 MCP 服务器（默认 38 个工具）、面向有 shell 的 Agent（Claude Code/Codex/Cursor 等）的 zotero-cli + agent skill（上下文占用 98 tokens），以及内嵌 Zotero 的聊天面板插件。支持按标题/作者/标签/全文/语义检索文献，读取 PDF 页区间与元数据，添加标注与笔记，通过 DOI/URL/BibTeX 写入条目。本地模式直接读 zotero.sqlite，写入需 Zotero 7+ 本地 API 或 web API key。语义搜索、OCR、PDF 页图等以 optional extras 形式提供。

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

- 一条包提供 MCP 服务器、CLI agent skill、Zotero 内置聊天插件三种接入方式
- 语义搜索支持本地/OpenAI/Gemini/Ollama embeddings
- Agent skill 前置上下文仅 98 tokens，按需加载完整命令参考
- 标注可精确定位到词、图表、公式，并支持 PDF 标注提取

## 适用场景

- 在 Claude Desktop 里对话式检索和总结自己的 Zotero 文献
- 让 Claude Code 等 Agent 直接操作文献库（添加条目、管理标签）
- 阅读 PDF 时在 Zotero 内侧栏向 AI 提问并跳转页码引用

## 场景标签

`科研工具` `语义搜索` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L22: **Zotero MCP** connects your Zotero research library with ChatGPT, Claude, and other AI assistants (e.g., Cherry St
> L30: ||**MCP server**|**`zotero-cli` + agent skill**|**Zotero Agent**|
> L43: - **Local or web**: in local mode reads come straight from `zotero.sqlite`; writes go to the running Zotero 10+ or 

## 星数曲线

```mermaid
xychart-beta
    title "54yyyu/zotero-mcp 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5836 --> 6421
    line [5884, 5908, 5916, 5925, 5942, 5959, 5976, 5993, 6004, 6020, 6030, 6039, 6064, 6077, 6094, 6110, 6119, 6136, 6169, 6193, 6230, 6260, 6296, 6336, 6373, 6373]
```

2026-11-12 5,884 → 2026-12-11 6,373（+489）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8fbf6c87f3f8` · [字段定义](../../DATASET.md)*
