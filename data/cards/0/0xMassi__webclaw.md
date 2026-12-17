# 0xMassi/webclaw

⭐ 2,493 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**为 LLM 与 AI agent 提供本地网页抓取与内容提取的 Rust 工具**

webclaw 是一个本地优先的网页内容提取工具，把 URL 转为干净的 markdown、JSON 与面向 LLM 的上下文。提供 CLI、REST API、MCP server 与 Python 绑定，可通过 npx 安装器接入 Claude Code、Claude Desktop、Cursor 等 MCP 兼容客户端，也可自托管 OSS server。功能覆盖单页抓取、爬取、CSS/XPath 选择器取值、表格转 JSON、按文本/正则找元素并扩展相似元素、按问题保留相关段落、生成带重叠的 RAG 分块与编号引用。托管 API webclaw.io 与本仓库开源版并存。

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

- CLI/MCP server/REST API/Python 绑定多种接入形式
- CSS 与 XPath 选择器、表格 JSON、find-text/--similar 批量元素选取
- --query 按问题打分保留段落，--chunk 生成 RAG 分块
- 预编译二进制（macOS/Linux/Windows）、Homebrew、Cargo、Docker 多渠道分发

## 适用场景

- 为 AI agent 与 RAG 管道准备干净的网页上下文与检索分块
- 通过 MCP 在 Claude/Cursor 等客户端里抓取网页
- 提取页面表格、字段与相似元素为结构化 JSON

## 场景标签

`网页抓取` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac
> L47: Use it from the terminal, wire it into Claude/Cursor through MCP, call the hosted API from your app, or self-host t

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2435 --> 2498
    line [2450, 2452, 2441, 2440, 2442, 2443, 2448, 2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474, 2476, 2481, 2482, 2481, 2483, 2485, 2487, 2493]
```

2026-11-18 2,450 → 2026-12-17 2,493（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a5ff97bfc516` · [字段定义](../../DATASET.md)*
