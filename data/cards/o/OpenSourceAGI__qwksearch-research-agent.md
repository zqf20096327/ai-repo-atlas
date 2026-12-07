# OpenSourceAGI/qwksearch-research-agent

⭐ 80 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/OpenSourceAGI/qwksearch-research-agent) · [官网](https://qwksearch.com) · 个人维护

**面向研究者的网络搜索与文献摘要 AI 工具集**

一个以「互联网作为自组织思维导图」为主题的搜索研究工具集，含多个模块：STREAM 提供跨 100+ 站点、10 类别的网络搜索与文章预览总结；REASON 是基于 Lexical 的研究笔记编辑器，支持 AI 重写、嵌套文档树与团队协作；Tractor 负责正文抽取、YouTube 字幕、PDF 转 HTML 与引用元数据提取。以 npm 包、Cloudflare Workers 部署、Tauri 桌面应用、浏览器扩展和 VS Code 扩展多种形态分发，附带 MCP server 供 MCP 客户端调用其搜索与抽取能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STREAM：100+ 站点、10 类别搜索与文章/PDF/YouTube 摘要预览
- Tractor：正文抽取、PDF 转 HTML、YouTube 字幕与 APA 引用提取
- 提供 MCP server、Tauri 桌面端、浏览器扩展与 VS Code 扩展
- REASON：基于 Lexical 的富文本研究编辑器，支持 AI 重写与团队协作

## 适用场景

- 检索并预览学术文章后再精读，自动生成引用格式
- 把 PDF 或 YouTube 视频转为结构化笔记
- 在 VS Code 侧边栏直接提问带引用的研究问题
- 为自己的应用集成网络搜索与网页抽取 API

## 场景标签

`科研工具` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L47: ## 🤖🔎 STREAM: Search with Top Result Extraction & Answer Model
> L51: - 🔍 **Web Search** - 100+ popular sites search across 10 categories: Web Search, Academic, Videos, Images, Files, N
> L118: - Monthly Downloads **qwksearch-mcp-server** — An MCP server that exposes web search, page extraction and JavaScri

## 星数曲线

```mermaid
xychart-beta
    title "OpenSourceAGI/qwksearch-research-agent 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-12-04", "2026-12-07"]
    y-axis "stars" 76 --> 81
    line [77, 78, 79, 80, 80]
```

2026-11-07 77 → 2026-12-07 80（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `fb8d8498bb55` · [字段定义](../../DATASET.md)*
