# illien-dev/svipall

⭐ 24 · Rust · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/illien-dev/svipall) · [官网](https://svipall.illien.dev) · 组织维护

**本地网页抓取与搜索 MCP：让 AI 应用绕过反爬墙读取网页**

运行在本机的网页抓取与搜索 MCP 服务器，为 Claude Code、Cursor 等 AI 应用提供网页读取能力：按五级递进策略访问页面（普通请求、隐藏浏览器、伪装浏览器、拟人浏览器、应对挑战），并把网页转成 Markdown。支持读取 TikTok、YouTube、Reddit、播客与 PDF/Office 文档，无密钥搜索多个引擎，提供页面变化监控与表格转电子表格。AGPL-3.0 许可，无遥测，不代理登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级递进访问策略应对反爬墙，并记录各站点有效方式
- 支持 TikTok/YouTube/Reddit/播客/PDF 等内容转文本
- 无 API key、无账号的多引擎网页搜索
- 本机运行，页面数据不经过第三方服务器

## 适用场景

- 让 Claude Code 或 Cursor 读取返回 403 的新闻或论坛页面
- 把 YouTube 视频字幕与 TikTok 内容整理给 AI 总结
- 监控商品页价格变化并通知
- 把商品列表或表格导出为电子表格

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Svipall: a local web scraping and web search MCP for your AI app
> L90: The hosted Firecrawl and Tavily APIs, and Crawl4AI's cloud, are services: your AI calls them with a key,

## 星数曲线

```mermaid
xychart-beta
    title "illien-dev/svipall 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-02 24 → 2026-12-08 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `26115ba66dcf` · [字段定义](../../DATASET.md)*
