# SandeepAi369/SearchWala

⭐ 67 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/SandeepAi369/SearchWala) · [官网](https://sandeepai369.github.io/SearchWala/) · 个人维护

**个人本地元搜索与引用式 AI 问答工具，可作 MCP 服务器**

单一 Rust 二进制，本地运行元搜索：并行查询 19 个引擎，按多索引共识对结果排序，读取整页并生成带可点击引用的 AI 回答，也可不接 LLM 直接输出来源引文。同一二进制内置零依赖 MCP 服务器，提供 search_web 等四个只读工具供 AI agent 调用。无账号、无遥测、无需搜索 API key，默认仅监听 127.0.0.1。支持 Homebrew、cargo、Docker 等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 引擎并行搜索，按独立索引共识排序结果
- 每个 [n] 引用链接到模型实际读取的原文文本
- 同一二进制内置零依赖 stdio/HTTP MCP 服务器
- 无需 LLM 仍可输出逐字引用的快速回答

## 适用场景

- 本地私人元搜索，获取带引用的答案
- 给 Claude、Cursor 等 agent 提供搜索工具
- 以 SearXNG 替代方式接入 Open WebUI 或 LibreChat
- 无 LLM 场景下获取排序来源与逐字引文

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### A private meta-search, web scraper, and MCP server — in one Rust binary
> L5: Ask a question or connect an AI agent. SearchWala searches 19 engines at once,
> L34: - **Built for AI agents.** The same binary is an MCP server for Claude, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "SandeepAi369/SearchWala 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 52 --> 68
    line [53, 54, 55, 54, 55, 56, 55, 57, 58, 59, 60, 61, 62, 63, 67, 67]
```

2026-11-29 53 → 2026-12-28 67（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aa0e6789064b` · [字段定义](../../DATASET.md)*
