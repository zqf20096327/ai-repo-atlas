# TulipFarm/huntsman

⭐ 19 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/TulipFarm/huntsman) · [官网](https://huntsman.tulipfarm.ai) · 组织维护

**自托管网页抓取器：将网页转为干净 Markdown 供 LLM/agent 使用**

单个 Go 二进制的自托管网页抓取服务，用 Lightpanda 渲染 JavaScript，按 EasyList 过滤广告、追踪器与 cookie 横幅，输出干净 Markdown。提供 Firecrawl 兼容的 /v1/scrape 等端点及内置 MCP 服务器，带 SQLite 队列支持批量（1–1,000 URL）与整站爬取、结果缓存、robots.txt 遵循、bearer token 认证与私网地址拦截。macOS/Linux 有安装脚本，Windows/服务器用 Docker 镜像，另附四种语言的客户端 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Firecrawl 兼容 /v1 API 与内置 MCP 服务器（5 个工具）
- Lightpanda 渲染 JS SPA，PDF 直接抓取，被反爬页面回退为纯 HTML
- SQLite 队列支持批量与整站爬取、按主机并发限制与结果缓存
- 官方 TypeScript/Python/Rust/Go 客户端 SDK

## 适用场景

- 为 Claude Code、Cursor 等 agent 提供网页读取能力
- 自托管替代方案抓取网页并输出 LLM 友好的 Markdown
- 批量抓取或整站爬取并缓存结果
- 为 AI 应用搭建本地网页抓取服务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L16: Huntsman is a small, self-hosted web scraper that turns any page into clean Markdown for LLMs, agents and search. I
> L18: and serves a Firecrawl-compatible `/v1/scrape` API and an MCP server from one Go binary. Run it on your machine and
> L118: Huntsman has a built-in MCP server at `/mcp`, using the Streamable HTTP transport, so

## 星数曲线

```mermaid
xychart-beta
    title "TulipFarm/huntsman 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14 --> 20
    line [16, 15, 16, 17, 19, 19]
```

2026-11-27 16 → 2026-12-26 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ace7965fc7d5` · [字段定义](../../DATASET.md)*
