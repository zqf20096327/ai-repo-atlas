# m92vyas/llm-reader

⭐ 324 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/m92vyas/llm-reader) · [官网](https://parseextract.com) · 个人维护

**把网页转为 LLM 友好输入文本的 Python 库**

将任意网页/URL 预处理为 LLM 友好的干净文本或 Markdown，用于 RAG、数据抓取、图片与网页链接提取。默认 HTTP 优先抓取（fetch_mode=auto），仅在需要 JS 渲染或触发反爬时回退浏览器；提供 MCP server（read_url/crawl_site 两个工具）、FastAPI 自托管服务器（兼容 Jina /r/{url} 与 Firecrawl 风格端点）、CLI，以及 BFS 爬站、代理轮换、SSRF 防护、TTL 缓存等能力。PyPI 安装，MIT 许可。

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

- url_to_llm_text 一行调用输出干净文本/Markdown
- MCP server 暴露 read_url 与 crawl_site 两个工具
- 自托管 FastAPI 服务器提供 Jina/Firecrawl 风格端点
- 内置代理轮换与带宽节省选项（block_media/fonts/trackers）

## 适用场景

- 为 RAG 流程准备网页正文与表格数据
- 抓取电商页面的产品名、价格、图片与页面链接
- 在 Claude Desktop/Cursor 等客户端中通过 MCP 读取和爬取网页
- 自托管网页转文本 API 服务

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Use this library to turn any webpage/url to LLM friendly text. Fully open source alternative to firecrawl and jina r
> L38: ### MCP Server (Claude Desktop, Cursor, Windsurf, Antigravity, Claude Code):

## 星数曲线

```mermaid
xychart-beta
    title "m92vyas/llm-reader 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 314 --> 325
    line [315, 317, 318, 319, 320, 321, 322, 323, 324, 324]
```

2026-11-28 315 → 2026-12-27 324（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7f5cb76f113a` · [字段定义](../../DATASET.md)*
