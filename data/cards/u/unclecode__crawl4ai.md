# unclecode/crawl4ai

⭐ 89,420 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/unclecode/crawl4ai) · [官网](https://crawl4ai.com/signin/?ref=github-about) · 个人维护

**为 AI 应用与 agent 生成 LLM 友好网页数据的开源爬虫库**

Apache-2.0 的 Python 爬虫库，将网页转为含标题、表格、代码与引用列表的 Markdown，支持 CSS/XPath/正则无 LLM 结构化抽取，也可接入任意 LLM 做 JSON schema 抽取；内置浏览器控制（Chromium/Firefox/WebKit、会话、代理、隐身模式）、深度爬取策略、自适应爬虫与缓存。提供 pip 库、crwl 命令行、Docker 自托管服务器（含 MCP、监控面板），官方另有托管 Cloud API（每月 1,000 免费额度）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.9 天,年发版 15,93 位贡献者
- 涨星:近 1 天 **+65**(自 20261016 起算)
- 安装:pypi 包 `crawl4ai` 月下载 1,275,996
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 生成 LLM 友好的 Markdown，含 Fit 过滤（Pruning/BM25/LLM 三种策略）
- 无 LLM 的 CSS/XPath/正则抽取与可复用 schema 生成器
- 浏览器控制：会话、代理轮换、隐身模式、CDP 远程浏览器
- Docker 自托管 REST 服务器与 MCP 接入，支持 AMD64/ARM64

## 适用场景

- 为 RAG 系统批量抓取网页并转成 Markdown 语料
- 从电商/新闻页面按 schema 抽取结构化 JSON
- 给 Claude Code 等 agent 挂载网页抓取与搜索 MCP
- 用 Docker 自建带 token 鉴权的爬虫服务

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: This repository is home to the Apache-2.0 crawler that powers Crawl4AI Cloud. Run it yourself with Python or Docker.
> L111: - **LLM-ready output**: smart Markdown with headings, tables, code and citation hints
> L163:  🐳 Self-hosting (Docker)

## 星数曲线

```mermaid
xychart-beta
    title "unclecode/crawl4ai 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 87843 --> 89563
    line [87986, 88048, 88087, 88135, 88207, 88369, 88441, 88494, 88540, 88577, 88624, 88706, 88844, 88890, 88923, 88958, 89023, 89051, 89111, 89154, 89188, 89235, 89266, 89309, 89353, 89381, 89420]
```

2026-11-27 87,986 → 2026-12-26 89,420（+1,434）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3dbb26946998` · [字段定义](../../DATASET.md)*
