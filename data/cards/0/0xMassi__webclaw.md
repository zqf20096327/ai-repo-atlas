# 0xMassi/webclaw

⭐ 2,487 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**本地网页内容提取工具：为 LLM 生成干净的 markdown/JSON**

用 Rust 编写的网页抓取与内容提取工具，将 URL 转为 markdown、JSON 及面向 LLM 的文本。提供 CLI、REST API、MCP server、Python 绑定与可自托管服务器。功能包括单页抓取、爬取、CSS/XPath 选择、表格转 JSON、按文本查找元素、按问题筛选内容、生成 RAG 分块与编号引用。提供 Homebrew、预编译二进制、Docker、Cargo、npm 安装器与 Python wheel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP server、REST API、SDK 多形态交付，可通过 MCP 接入 Claude Code、Cursor 等工具
- 支持 CSS/XPath 选择器、表格 JSON、文本查找与相似元素泛化
- --query 按问题评分段落，--chunk 生成带 heading_path 的 RAG 分块
- 无需 API key 的本地提取，支持自托管服务器

## 适用场景

- 为 AI agent 或 RAG 管道抓取网页并生成 LLM 可用的上下文
- 提取页面数据表格或结构化字段为 JSON
- 将文档站爬取并分块后导入检索索引

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Turn websites into clean markdown, JSON, and LLM-ready context.
> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2436 --> 2491
    line [2446, 2450, 2452, 2441, 2440, 2442, 2443, 2448, 2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474, 2476, 2481, 2482, 2481, 2483, 2485, 2487]
```

2026-11-17 2,446 → 2026-12-16 2,487（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `07a07dfc9488` · [字段定义](../../DATASET.md)*
