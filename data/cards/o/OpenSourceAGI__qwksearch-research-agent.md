# OpenSourceAGI/qwksearch-research-agent

⭐ 80 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/OpenSourceAGI/qwksearch-research-agent) · [官网](https://qwksearch.com) · 个人维护

**面向研究者的搜索与文献提取 Agent 套件，含 MCP 服务**

一个以'将互联网重组为自组织思维导图'为目标的搜索研究套件：STREAM 提供多类别站点搜索、文章/PDF/YouTube 预览摘要与追问；REASON 提供基于 Lexical 的富文本研究编辑器，含文档树、AI 改写与团队协作；Tractor 抽取网页正文、YouTube 字幕与 PDF 结构化文本并生成 APA 引用。技术栈为 Bun/Next.js/Cloudflare Workers，另提供 Tauri 桌面端、浏览器扩展、VS Code 插件及十余个 npm 子包（含 MCP server 与 API client）。安装需 bun 拉取源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STREAM 搜索：100+ 站点、10 类别，支持 PDF/DOCX/Google Docs/Youtube 文件提问
- Tractor 文本抽取：正文识别、YouTube 时间戳字幕、PDF 转 HTML、引用元数据提取（9 万姓名库校验）
- REASON 编辑器：文档树、AI 改写、全文搜索、团队权限与 Google Docs 集成
- 多形态分发：桌面端（Tauri）、浏览器扩展、VS Code 插件、MCP server

## 适用场景

- 阅读长文章前先抽取摘要与引用
- 组织研究笔记并让 AI 改写润色
- 让 Claude Desktop 等 MCP 客户端通过 QwkSearch 搜索网页

## 场景标签

`知识库管理` `科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L47: ## 🤖🔎 STREAM: Search with Top Result Extraction & Answer Model
> L78: 1. **Main Content Detection**: Extract the main content from a URL by combining Mozilla Readability and Postlight M
> L118: - Monthly Downloads **qwksearch-mcp-server** — An MCP server that exposes web search, page extraction and JavaScri

## 星数曲线

```mermaid
xychart-beta
    title "OpenSourceAGI/qwksearch-research-agent 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-17"]
    y-axis "stars" 78 --> 81
    line [79, 80, 80]
```

2026-11-18 79 → 2026-12-17 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `09022f2dd6cb` · [字段定义](../../DATASET.md)*
