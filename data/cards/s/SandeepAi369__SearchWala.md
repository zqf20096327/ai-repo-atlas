# SandeepAi369/SearchWala

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/SandeepAi369/SearchWala) · [官网](https://sandeepai369.github.io/SearchWala/) · 个人维护

**面向个人用户的本地元搜索工具：聚合 19 个引擎生成带引用的回答**

单一 Rust 二进制，本地运行的元搜索与网页抓取服务：并行查询 19 个引擎，按多索引共识排序结果，全文提取页面内容，生成带可点击引用的回答；内置零依赖 MCP 服务器，可接入各类 AI 客户端与代理。支持 Auto/Fast/Deep Research/Study/Academic 五种模式与领域过滤、域名黑白名单、本地 SQLite 聊天存档及语音朗读（Hindi/English）。LLM 可选，不配置时仍输出排序来源与逐字摘录回答。默认仅监听 127.0.0.1，无账户与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 引擎并行共识排序，Bing 系引擎计为一票
- 零依赖内置 MCP 服务器（stdio/Streamable HTTP），一条命令接入客户端
- SearXNG 兼容 JSON 端点，可对接 Open WebUI/LibreChat 等
- 五种搜索模式与 include/exclude/strict 域名控制

## 适用场景

- 本地隐私优先的问答式搜索，替代上传历史的云搜索服务
- 给 AI 代理（Claude/Cursor/VS Code 等）提供多引擎共识搜索与网页提取工具
- 学术文献检索（OpenAlex/arXiv）与深度研究报告生成
- 为 Open WebUI/LibreChat 提供零配置 SearXNG 兼容搜索后端

## 场景标签

`网页抓取` `科研工具` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5: Ask a question or connect an AI agent. SearchWala searches 19 engines at once,
> L39: - **Built-in MCP server (zero dependencies).** Plug SearchWala into Claude, Cursor, VS Code, Antigravity, Gemini CL
> L172: SearchWala ships a native, zero-dependency **Model Context Protocol (MCP)** server in the same single Rust binary—

## 星数曲线

```mermaid
xychart-beta
    title "SandeepAi369/SearchWala 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 45 --> 61
    line [46, 48, 49, 51, 52, 53, 54, 55, 54, 55, 56, 55, 57, 58, 59, 60, 60]
```

2026-11-19 46 → 2026-12-18 60（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cab6f2dc75ff` · [字段定义](../../DATASET.md)*
