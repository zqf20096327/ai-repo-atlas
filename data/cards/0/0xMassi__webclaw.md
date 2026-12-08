# 0xMassi/webclaw

⭐ 2,476 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**面向 LLM 的本地网页内容提取工具：URL 转干净的 Markdown/JSON**

以 Rust 编写的网页内容提取工具，提供 CLI、MCP server、REST API、SDK 与可自托管 server 四种形态。核心机制：将 URL 转为 Markdown/JSON/LLM 优化文本，支持主内容过滤、include/exclude 选择器、CSS/XPath 取值、表格转 JSON、按文本查找元素及相似元素归纳、按问题打分保留相关段落、为 RAG 生成带 heading_path 与 token 估算的分块、链接编号引用。提供 npm 安装器自动配置 MCP，支持 JS 渲染页面，Python 包捆绑二进制且无 API key。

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

- CLI / MCP server / REST API / SDK / 自托管 server 多形态交付
- CSS 选择器与 XPath 1.0 取值，--similar 用一个示例归纳整组元素
- --chunk 按 paragraph/list/table 边界生成带 heading_path 与 token 估算的 RAG 分块
- MCP 接入 Claude Code / Cursor / Windsurf 等，npx create-webclaw 自动配置

## 适用场景

- 把网页转成干净的 Markdown 给 LLM 或 RAG 管道当上下文
- 抓取页面数据表格并导出 JSON
- 为搜索索引生成带标题路径的文档分块
- 通过 MCP 让编码助手直接读取网页内容

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac
> L47: Use it from the terminal, wire it into Claude/Cursor through MCP, call the hosted API from your app, or self-host t

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2433 --> 2477
    line [2436, 2439, 2440, 2442, 2443, 2446, 2450, 2452, 2441, 2440, 2442, 2443, 2448, 2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474, 2474]
```

2026-11-08 2,436 → 2026-12-08 2,474（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0a8230d0c8a8` · [字段定义](../../DATASET.md)*
