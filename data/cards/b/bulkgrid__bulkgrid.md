# bulkgrid/bulkgrid

⭐ 91 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/bulkgrid/bulkgrid) · [官网](https://bulkgrid.com) · 组织维护

**为应用与 AI agent 提供网页搜索、抓取与索引检索的开发者工具**

Bulkgrid 是一个托管型 Web 数据平台的公共开发者工具仓库，能力覆盖网页/图片/新闻搜索、站点 URL 映射、页面抓取（Markdown/HTML/文本/截图）、深度爬取、按 JSON schema 的结构化抽取，以及可维护的网站与 GitHub 内容索引检索。提供 TypeScript SDK、Python SDK（同步/异步）、CLI、远程 MCP 服务端与六个 agent 技能包。API 后端、爬取与索引引擎维护在私有仓库，本仓库不含可自托管后端。SDK 与 CLI 代码为 UNLICENSED，Python SDK 为专有许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Search/Map/Crawl/Deep Crawl/Extract/Index 六项能力，可独立或组合使用
- 远程 MCP 服务端接入 Claude、ChatGPT 等 agent 客户端
- CLI 捆绑六个 agent 技能（index/search/crawl/extract/parse/sources）
- TypeScript 与 Python SDK，附 OpenAPI 规范与示例

## 适用场景

- 为 RAG 应用抓取网页并构建可检索的内容索引
- 让 AI agent 通过 MCP 搜索网页并引用来源 URL
- 按 JSON schema 从页面抽取结构化字段
- 将本地文档与图片转换为 Markdown

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L114: ## Connect your AI agent
> L119: https://bulkgrid.com/api/v1/mcp
> L188: These tools connect to the hosted Bulkgrid service. The API backend, MCP service, crawling and indexing engines, d

## 星数曲线

```mermaid
xychart-beta
    title "bulkgrid/bulkgrid 星数(近 8 点)"
    x-axis ["2026-10-24", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-11"]
    y-axis "stars" 0 --> 103
    line [3, 66, 60, 94, 91, 92, 91, 91]
```

2026-10-24 3 → 2026-12-11 91（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `478864c7d28f` · [字段定义](../../DATASET.md)*
