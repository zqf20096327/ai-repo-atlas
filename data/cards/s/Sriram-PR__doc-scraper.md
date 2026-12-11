# Sriram-PR/doc-scraper

⭐ 113 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Sriram-PR/doc-scraper) · [官网](https://sriram-pr.github.io/doc-scraper/) · 个人维护

**给 coding agent 提供离线文档搜索的 Go 爬虫/MCP 服务器**

用 Go 编写的可配置、并发、可断点续爬的文档站爬虫：将技术文档站抽取为干净的 GitHub-Flavored Markdown（含 pages.jsonl、llms.txt、llms-full.txt），并通过 MCP 服务器向 coding agent 提供 BM25 离线搜索与页面读取工具，无需网络访问。自动识别 30+ 文档生成器框架（Docusaurus、Sphinx 等），遵守 robots.txt 与速率限制，支持增量重爬与 watch 模式。通过二进制、go install、Docker 或 MCPB 安装，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 agent 提供 search_docs/read_page 等 13 个工具，离线查询本地语料
- 识别 30+ 文档框架，含 Readability 回退与 JS-only 页面报告
- 输出含 frontmatter 的 Markdown 及 pages.jsonl/llms.txt/llms-full.txt
- 支持增量重爬、watch 模式与 get_freshness/diff_crawl 新鲜度工具

## 适用场景

- 为 Claude Code 等编码 agent 离线接入指定文档站
- 把文档站爬取为 RAG 或训练用的 Markdown 语料
- 定期 watch 文档更新并对比两次爬取差异

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L13: doc-scraper crawls documentation sites into clean Markdown and serves them to coding agents over MCP. Your agent se
> L19: - **Offline search for agents:** BM25 full-text search (`search_docs`) and page reads (`read_page`) over the stored
> L51: claude mcp add --transport stdio doc-scraper -- /path/to/doc-scraper mcp-server -config /path/to/config.yaml

## 星数曲线

```mermaid
xychart-beta
    title "Sriram-PR/doc-scraper 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 108 --> 114
    line [109, 110, 111, 113, 113]
```

2026-11-12 109 → 2026-12-11 113（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7f491b747df5` · [字段定义](../../DATASET.md)*
