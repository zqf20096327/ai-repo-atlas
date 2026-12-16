# m92vyas/llm-reader

⭐ 320 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/m92vyas/llm-reader) · [官网](https://parseextract.com) · 个人维护

**把网页转为 LLM 友好输入文本的 Python 库**

提供网页 URL 到 LLM 友好文本的转换：默认 HTTP 优先抓取，必要时回退浏览器渲染 JS 页面，输出去头尾、防 SSRF、带 TTL 缓存的 Markdown。以 Python 库、CLI、FastAPI 自托管 API 及 MCP 服务器（read_url/crawl_site 两个工具）四种形态提供，支持网站 BFS 爬取与代理配置。定位为 firecrawl 与 Jina Reader API 的开源替代；JS 重页面需另装 Playwright Chromium。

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

- Python 库、CLI、自托管 FastAPI API、MCP 服务器四种使用形态
- HTTP 优先抓取并按需回退浏览器渲染
- read_url 与 crawl_site 两个 MCP 工具（BFS 爬取、路径过滤）
- 内置代理配置：代码直传/环境变量/配置文件三种方式

## 适用场景

- 为 RAG 系统预处理网页输入
- AI 网页抓取中提取商品名、链接、表格等结构化信息
- 通过 MCP 在 Claude Desktop/Cursor 等客户端中读取与爬取网页
- 自托管网页转 Markdown 服务

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Pre-processing webpage before giving it as input to the LLM improves extraction/scraping accuracy especially if you 
> L7: Use this library to turn any webpage/url to LLM friendly text. Fully open source alternative to firecrawl and jina r
> L21: ### MCP Server (Claude Desktop, Cursor, Windsurf, Antigravity, Claude Code):

## 星数曲线

```mermaid
xychart-beta
    title "m92vyas/llm-reader 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 314 --> 321
    line [316, 315, 317, 318, 319, 320, 320]
```

2026-11-17 316 → 2026-12-16 320（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `908911b286e1` · [字段定义](../../DATASET.md)*
