# SandeepAi369/SearchWala

⭐ 70 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/SandeepAi369/SearchWala) · [官网](https://sandeepai369.github.io/SearchWala/) · 个人维护

**本地运行的元搜索工具：聚合 19 个引擎并给出带引用的回答**

单个 Rust 二进制，提供网页 UI、CLI 与 MCP 服务器三种使用方式。搜索时并行查询 19 个引擎，按多个独立索引的一致性对结果排序，抓取整页内容后生成带可点击引用的回答；无 LLM 时仍返回排序来源与逐字摘录。支持 OpenAI、Anthropic、Gemini、Groq、DeepSeek、Ollama 等 OpenAI 兼容提供商。默认仅监听 127.0.0.1，无账号与遥测，通过 Homebrew、cargo、预编译二进制、源码构建或 Docker 安装。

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

- 19 引擎并行元搜索，按独立索引共识排序
- 回答中的每个引用链接到模型实际读取的原文片段
- 同一二进制内置零依赖 stdio MCP 服务器，提供 4 个只读工具
- 五种模式从 Fast（2–4 秒）到 Deep Research（约 150 页）

## 适用场景

- 在本地隐私环境下做带引用来源的问答搜索
- 为 Claude、Cursor、VS Code 等 AI 客户端提供搜索与网页提取工具
- 作为 SearXNG 替代接入 Open WebUI 或 LibreChat

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Ask a question or connect an AI agent. SearchWala searches 19 engines at once,
> L34: - **Built for AI agents.** The same binary is an MCP server for Claude, Cursor,
> L111: **Add an AI model (optional):** Settings → choose a provider → paste a key →

## 星数曲线

```mermaid
xychart-beta
    title "SandeepAi369/SearchWala 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 53 --> 71
    line [55, 54, 55, 56, 55, 57, 58, 59, 60, 61, 62, 63, 67, 70, 70]
```

2026-12-02 55 → 2026-12-31 70（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4341b18b7da` · [字段定义](../../DATASET.md)*
