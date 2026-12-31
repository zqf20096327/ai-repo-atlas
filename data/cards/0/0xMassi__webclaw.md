# 0xMassi/webclaw

⭐ 2,541 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**给 AI agent 与 RAG 管道的本地网页内容提取 CLI/API**

以 Rust 实现的网页抓取与内容提取工具：将 URL 转为干净的 markdown、JSON 或 LLM 优化文本，支持单页抓取、站点爬取、CSS/XPath 选择器取值、表格转 JSON、按文本/正则查找元素、按问题筛选内容块，以及面向检索索引/RAG 管道的分块输出（含 token 估算与重叠）。提供 CLI、MCP server、REST API、Python 包与可自托管服务器，托管的 webclaw.io API 与本仓库开源版并存。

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

- 单工具输出 markdown/JSON/LLM 优化文本，含 --chunk 分块与 --citations 引用编号
- CSS/XPath 选择器、--find-text/--similar 示例驱动的元素选取
- CLI、MCP server、REST API、Python 包多种接入形态，无 API key 使用本地提取
- npx create-webclaw 自动为 MCP 兼容客户端配置服务

## 适用场景

- 为 RAG 管道把文档站抓取并切成带 heading_path 的检索分块
- 让 Claude/Cursor 等 agent 通过 MCP 直接抓取网页内容
- 用 CSS/XPath 批量抽取商品、列表等结构化数据
- 自托管提取服务替代调用托管 API

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Turn websites into clean markdown, JSON, and LLM-ready context.
> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2455 --> 2548
    line [2462, 2466, 2471, 2473, 2474, 2476, 2481, 2482, 2481, 2483, 2485, 2487, 2493, 2498, 2500, 2504, 2508, 2511, 2516, 2521, 2525, 2529, 2531, 2533, 2540, 2541]
```

2026-12-02 2,462 → 2026-12-31 2,541（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `57b8966c674f` · [字段定义](../../DATASET.md)*
