# KnockOutEZ/wigolo

⭐ 5,580 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**给 AI agent 的本地优先网页工具：搜索、抓取、爬取与研究**

wigolo 是一个面向 AI agent 的本地优先网页能力层，通过 MCP 服务器、REST API（wigolo serve）与 TypeScript/Python SDK 提供十个工具：search、fetch、crawl、extract、cache、find_similar、research、agent、diff/watch。核心搜索/抓取/爬取无需 API key，重排序与嵌入模型在本机运行，数据留存于 ~/.wigolo/。research 与 agent 的综合答案需配 LLM provider（Gemini/anthropic/openai/groq/Ollama 任一，或无 key 返回原始 brief）。要求 Node ≥22，约 1.5 GB 磁盘，支持 macOS/Linux/Windows，另提供 Docker、Homebrew 与单文件二进制渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十个工具经 MCP、REST、SDK、CLI 多种表面提供
- 核心搜索/抓取/爬取/缓存无需 API key，嵌入与重排序在本机运行
- fetch 经分层路由从 HTTP 自动升级到无头浏览器，处理反爬与 SPA
- --agents 参数一条命令写入 claude-code、cursor 等客户端的 MCP 配置

## 适用场景

- 给编码 agent 接入本地搜索抓取工具而不走云端 API
- 自托管 agent 通过 REST 端点调用网页研究能力
- 监控页面变更并通过 webhook 推送差异

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L33: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L47: - **Any other setup** — any MCP client, agent framework, or self-hosted agent registers `npx -y wigolo` in its own 

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5529 --> 5582
    line [5533, 5536, 5539, 5540, 5541, 5543, 5544, 5548, 5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576, 5574, 5576, 5578, 5578]
```

2026-11-08 5,533 → 2026-12-08 5,578（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0dcacfc6cf58` · [字段定义](../../DATASET.md)*
