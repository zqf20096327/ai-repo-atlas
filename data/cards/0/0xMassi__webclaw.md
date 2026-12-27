# 0xMassi/webclaw

⭐ 2,531 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**面向 LLM 的本地网页内容抽取工具：抓取、爬取、结构化输出**

以 Rust 实现的网页内容抽取工具，将 URL 转为干净的 markdown、JSON 与面向 LLM 的上下文；提供 CLI、MCP server、REST API 与 SDK 形态，可自托管 OSS server，另有托管版 webclaw.io API。功能覆盖单页抓取、站点爬取、CSS/XPath 选择器取值、表格转 JSON、按文本/正则定位元素并以 --similar 泛化同类元素、按问题过滤段落、按 token 切分 chunk 供 RAG 检索、链接转编号引用。页面需要 JavaScript 时先渲染再抽取，Python 包内嵌二进制文件且无 API key。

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

- CLI / MCP server / REST API / Python SDK 多形态提供，无需 API key
- CSS 与 XPath 选择器取值、--similar 一键泛化同类元素选择器
- --chunk 按 token 切分并输出 heading_path，适配检索与 RAG 管道
- 表格转 JSON、按问题打分保留相关内容块

## 适用场景

- 给 AI agent 提供干净的网页上下文而非原始 HTML
- 为 RAG 管道批量爬取站点并生成带标题路径的 chunk
- 用选择器从电商或列表页批量抽取结构化字段
- 通过 MCP 把网页抽取能力接入 Claude/Cursor 等客户端

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Turn websites into clean markdown, JSON, and LLM-ready context.
> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2445 --> 2538
    line [2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474, 2476, 2481, 2482, 2481, 2483, 2485, 2487, 2493, 2498, 2500, 2504, 2508, 2511, 2516, 2521, 2525, 2529, 2531]
```

2026-11-28 2,452 → 2026-12-27 2,531（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7b04cae9f16` · [字段定义](../../DATASET.md)*
