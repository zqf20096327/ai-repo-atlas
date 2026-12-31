# Chelik22/ObsCrawl

⭐ 11 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Chelik22/ObsCrawl) · [官网](https://crates.io/crates/obscrawl) · 个人维护

**无 Chromium 的本地爬虫：把网站转为干净的 Markdown 供 LLM 使用**

基于 Rust 无头浏览器 Obscura（内嵌 V8 渲染 JavaScript）的爬虫 CLI 与 MCP 服务器，无需 Chromium、账户或 API key，全程本地运行。提供单页抓取、广度优先整站爬取（含 robots.txt 与 sitemap）、URL 映射、截图、PDF 导出、变更追踪、反爬重试（普通→stealth 阶梯）与 llms.txt 生成；默认输出 Markdown，兼容 Firecrawl v1 JSON 形状；通过 `mcp`/`serve` 子命令向 AI agent 提供工具。README 如实列出局限：JS 菜单内的链接不会被 crawl 跟随、无验证码求解与内置代理池。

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

- 单页渲染 43 MB 内存，无需 Chromium，提供各平台预编译压缩包
- MCP 服务器与自有 HTTP API：fetch/scrape/crawl/map/screenshot/act 六个工具
- Firecrawl v1 兼容 JSON 输出（--format firecrawl-json）
- robots.txt/sitemap 处理、变更追踪与自动反爬重试阶梯

## 适用场景

- 为 RAG 系统批量抓取文档站并打包（pack 命令）
- 给 Claude Code/Cursor 等 MCP 客户端提供网页抓取工具
- 在小型 VPS 上以多 worker 爬取 JS 重的站点
- 生成站点 llms.txt 供 LLM 使用

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: ObsCrawl is a crawling CLI and MCP server built on
> L18: tracking, anti-bot retries, PDF export, and tools AI agents can call.
> L28: - **Agent-ready.** `obscrawl mcp` plugs into Claude Code, Cursor and any

## 星数曲线

```mermaid
xychart-beta
    title "Chelik22/ObsCrawl 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-27", "2026-12-31"]
    y-axis "stars" 6 --> 13
    line [7, 8, 9, 11, 12, 11, 11]
```

2026-12-16 7 → 2026-12-31 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `2a010d0ccdff` · [字段定义](../../DATASET.md)*
