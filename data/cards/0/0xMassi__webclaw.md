# 0xMassi/webclaw

⭐ 2,481 · Rust · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护 · 中文 README

**本地网页内容提取工具：为 LLM 输出干净的 markdown/JSON**

用 Rust 实现的网页抓取与内容提取工具，把 URL 转成干净的 markdown、JSON 和面向 LLM 的文本。提供 CLI、REST API、MCP server、SDK 与可自托管服务器，宿主版 API 另行提供。支持单页抓取、爬取、CSS/XPath 选择器取值、表格转 JSON、按文本查元素及相似元素泛化、按问题筛选段落、按 token 切块输出供检索/RAG 管道使用，链接可输出为编号引用。可经 npx 安装器接入 Claude Code、Cursor 等 MCP 客户端。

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

- CLI、REST API、MCP server、Python 包多种交付形态，无需 API key
- CSS/XPath 选择器取值、表格转 JSON、按文本查找与 --similar 泛化选择器
- --chunk 按 token 估算切块，含 heading_path 与重叠参数，供 RAG 检索使用
- --query 按问题对段落评分，只保留回答问题的内容块

## 适用场景

- 把网页转成干净 markdown 喂给 AI agent 或 RAG 管道
- 抓取页面数据表格并输出为结构化 JSON
- 为搜索索引生成带标题路径的文本分块
- 通过 MCP 把网页提取能力接入 Claude/Cursor 等工具

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Turn websites into clean markdown, JSON, and LLM-ready context.
> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2436 --> 2485
    line [2440, 2442, 2443, 2446, 2450, 2452, 2441, 2440, 2442, 2443, 2448, 2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474, 2476, 2481, 2481]
```

2026-11-12 2,440 → 2026-12-11 2,481（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `66916b6fdc3f` · [字段定义](../../DATASET.md)*
