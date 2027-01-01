# OpenSourceAGI/qwksearch-research-agent

⭐ 83 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/OpenSourceAGI/qwksearch-research-agent) · [官网](https://qwksearch.com) · 个人维护

**研究型搜索代理套件：检索、摘要、引用与写作辅助**

面向研究者的 AI 搜索与文献处理平台，包含多个可独立使用的组件：STREAM 搜索（100+ 站点、10 类目，文章预览与 APA 引用摘要）、REASON 富文本写作编辑器（基于 Lexical，支持文档树、全文检索、AI 改写、团队协作）、Tractor 正文/PDF/YouTube 字幕抽取，以及约 15 个 npm 包（引用抽取、域名排名、MCP 服务器等）。支持多种语言模型选择，可部署到 Cloudflare Workers，提供桌面端与 VS Code 扩展。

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

- STREAM 搜索覆盖 100+ 站点 10 类目，支持 PDF/DOCX/YouTube 文件提问
- Tractor 抽取器结合 Mozilla Readability 与 Postlight Mercury，含 100+ 站点适配器
- extract-cite 支持 APA/MLA/Chicago/Harvard/IEEE/BibTeX 多格式引用并做置信度评分
- 提供 qwksearch-mcp-server，可被 Claude Desktop 等客户端调用来搜索网页

## 适用场景

- 搜索学术论文并自动生成带引用的摘要与主题大纲
- 上传 PDF 或粘贴 YouTube 链接直接提问
- 用 REASON 编辑器整理研究笔记并让 AI 改写润色
- 把网页搜索与抽取能力作为 MCP 工具接入自己的 agent

## 场景标签

`科研工具` `RAG` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L41: ## 🤖🔎 STREAM: Search with Top Result Extraction & Answer Model
> L46: - 📝 **Article Preview** - Extract, format with APA cite, and summarize articles, PDFs, Youtube, and URLs before rea
> L112: - Monthly Downloads **qwksearch-mcp-server** — An MCP server that exposes web search, page extraction and JavaScri

## 星数曲线

```mermaid
xychart-beta
    title "OpenSourceAGI/qwksearch-research-agent 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 78 --> 84
    line [79, 80, 81, 83, 83]
```

2026-12-02 79 → 2027-01-01 83（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `38049ef81dca` · [字段定义](../../DATASET.md)*
