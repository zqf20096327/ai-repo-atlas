# RustXNG/RustXNG

⭐ 1,011 · Rust · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/RustXNG/RustXNG) · 个人维护

**自托管元搜索引擎：为 AI agent 提供检索与页面抓取**

基于 SearXNG 设计、以 Rust 编写的自托管元搜索引擎，聚合多个外部搜索源的结果，不维护网络级索引（可经 rustxng-index 建本地索引并导入 Wikipedia dump）。通过 JSON API 与内置 MCP 服务器向 AI agent 暴露 search、read_page、scrape_page 三个只读工具，另有 /scrape、/crawl、/map、/extract 等面向 agent 的端点。分 standard/full/clean 三种 provider 配置，页面抓取遵守 robots.txt 并过滤非公网地址。发布 Linux/macOS/Windows 二进制，也可用 Cargo 或 Docker 安装；PDF 提取需 Poppler，JS 渲染页需可选 Firefox 渲染器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 search/read_page/scrape_page 三个只读工具
- JSON API 支持 CSV/RSS/HTML 输出及 /scrape、/crawl、/map、/extract 端点
- standard/clean/full 三种搜索配置，standard 为 35 个免密钥条目
- 抓取检查非公网地址并遵循 robots.txt（RFC 9309）

## 适用场景

- 给 AI agent 接入自托管的网络检索与页面阅读工具
- 在本地用 clean 配置只搜索自建索引与 Wikipedia dump
- 为 RAG 流程抓取页面正文并提取结构化记录

## 场景标签

`RAG` `语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: RustXNG is a self-hosted metasearch engine written in Rust, based on SearXNG. It combines results from external sear
> L39: ## Use from an AI agent
> L43: Start the built-in MCP server:

## 星数曲线

```mermaid
xychart-beta
    title "RustXNG/RustXNG 星数(近 9 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 975 --> 1014
    line [978, 982, 983, 988, 993, 996, 995, 999, 1011]
```

2026-11-16 978 → 2026-12-18 1,011（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d2b56106d31e` · [字段定义](../../DATASET.md)*
