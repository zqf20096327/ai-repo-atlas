# SandeepAi369/SearchWala

⭐ 55 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/SandeepAi369/SearchWala) · [官网](https://sandeepai369.github.io/SearchWala/) · 个人维护

**面向个人与 AI agent 的本地元搜索：19 引擎共识检索并输出带引用答案**

以单个 Rust 二进制运行的私有元搜索与网页抓取服务：并行查询 19 个搜索引擎，按独立索引共识排序结果，抓取并清洗整页内容（Markdown 表格、LaTeX、发布日期），生成带可点击引用的 AI 答案；无 LLM 时仍返回排序来源与逐字引用的简答。内置零依赖 MCP 服务器（stdio 或 /mcp），供 Claude、Cursor 等客户端调用 search_web/extract_url 等工具。聊天记录存本地 SQLite，默认仅监听 127.0.0.1，搜索无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 引擎并行搜索，按独立索引共识数排序来源
- 带引用的 AI 答案，每个 [n] 链接到模型看到的原文；无 LLM 也可运行
- 零依赖 MCP 服务器（stdio/Streamable HTTP），提供 search_web、extract_url、search_passages 等工具与域名级过滤
- 聊天与记忆全部存本地 SQLite，默认 127.0.0.1 且无遥测

## 适用场景

- 为 AI agent/客户端提供多引擎共识搜索与网页提取工具
- 本地私有化的带引用问答与深度研究报告生成
- 学术模式下检索 OpenAlex 与 arXiv 文献综述
- 不希望搜索历史上传给搜索引擎的日常检索

## 场景标签

`网页抓取` `RAG` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### A private meta-search, web scraper, and MCP server — in one Rust binary
> L5: Ask a question or connect an AI agent. SearchWala searches 19 engines at once,
> L39: - **Built-in MCP server (zero dependencies).** Plug SearchWala into Claude, Cursor, VS Code, Antigravity, Gemini CL

## 星数曲线

```mermaid
xychart-beta
    title "SandeepAi369/SearchWala 星数(近 17 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 17 --> 58
    line [20, 29, 35, 36, 37, 41, 43, 44, 45, 46, 48, 49, 51, 52, 53, 54, 55]
```

2026-10-28 20 → 2026-12-02 55（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `8b9404f1e592` · [字段定义](../../DATASET.md)*
