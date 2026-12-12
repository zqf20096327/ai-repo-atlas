# supadata-ai/mcp

⭐ 67 · TypeScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/supadata-ai/mcp) · [官网](https://supadata.ai) · 组织维护

**为 AI agent 提供 Supadata 视频转录与网页抓取的 MCP 服务器**

Supadata 官方的 MCP 服务器，供 Claude、ChatGPT、Cursor 等 AI 客户端接入 Supadata 能力。提供 transcript（视频转录）、metadata（媒体元数据）、extract（AI 结构化抽取）、scrape（单页抓取）、map（URL 发现）、crawl（多页爬取）六类工具，覆盖 YouTube、TikTok、Instagram、Twitter 与文件 URL。支持托管 HTTP 端点（OAuth 2.1 或 x-api-key）与本地 stdio 两种运行方式；本地运行需 Supadata API key，通过 npx 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六类 MCP 工具：转录/元数据/AI 抽取/单页抓取/URL 发现/多页爬取
- 支持 YouTube、TikTok、Instagram、Twitter 及文件 URL
- 托管服务（OAuth 2.1 / x-api-key）与本地 stdio 两种运行方式
- Claude、ChatGPT、Cursor 可一键添加连接

## 适用场景

- 让 AI agent 读取视频转录文本
- 在 agent 工作流中抓取和爬取网页内容
- 从视频内容抽取结构化数据

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Use Supadata in your AI agent: video transcripts, media metadata, web scraping, crawling, and site discovery. This r
> L28: Other MCP clients can connect to the hosted server at `https://api.supadata.ai/mcp` (OAuth, or an `x-api-key` heade

## 星数曲线

```mermaid
xychart-beta
    title "supadata-ai/mcp 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-21", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 62 --> 68
    line [63, 64, 65, 66, 67, 67]
```

2026-11-13 63 → 2026-12-12 67（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `205dcab9de59` · [字段定义](../../DATASET.md)*
