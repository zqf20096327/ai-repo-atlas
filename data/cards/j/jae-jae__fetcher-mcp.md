# jae-jae/fetcher-mcp

⭐ 1,088 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/jae-jae/fetcher-mcp) · [官网](https://1team.top) · 个人维护 · 中文 README

**供 MCP 客户端调用的网页抓取 MCP 服务器，基于 Playwright**

基于 Playwright 无头浏览器的 MCP 服务器，向 MCP 客户端提供 fetch_url 与 fetch_urls 两个工具：执行 JavaScript 以获取动态页面内容，用 Readability 算法提取正文并去除广告与导航，默认输出 Markdown，也可返回 HTML 或纯文本；支持多 URL 并行抓取、屏蔽图片等资源、超时与导航等待参数。通过 npx 直接运行，可配置到 Claude Desktop，支持 stdio 与 HTTP/SSE 传输并提供 REST 端点，也可用 Docker 部署。HTTP 模式无鉴权，README 提示仅在可信网络使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 执行 JavaScript，抓取动态渲染页面
- Readability 正文提取，默认输出 Markdown
- fetch_urls 多标签页并行批量抓取
- 支持 stdio/HTTP/SSE 传输与 OpenAPI REST 端点

## 适用场景

- 让 MCP 客户端读取需要 JS 渲染的网页正文
- 批量抓取多个 URL 内容供后续分析
- 配合 debug 模式手动登录后抓取需鉴权的页面

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L14: MCP server for fetch web page content using Playwright headless browser.
> L79: Configure this MCP server in Claude Desktop:
> L136: - `fetch_urls` - Batch retrieve web page content from multiple URLs in parallel

## 星数曲线

```mermaid
xychart-beta
    title "jae-jae/fetcher-mcp 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1086 --> 1090
    line [1087, 1088, 1089, 1088, 1087, 1088, 1087, 1088, 1088]
```

2026-11-07 1,087 → 2026-12-07 1,088（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `604297bf492c` · [字段定义](../../DATASET.md)*
