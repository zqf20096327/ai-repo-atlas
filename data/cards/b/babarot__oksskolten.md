# babarot/oksskolten

⭐ 518 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/babarot/oksskolten) · [官网](https://oksskolten.com) · 个人维护

**自托管 RSS 阅读器：全文抓取并内置 AI 摘要/翻译/对话**

自托管的 RSS/Atom 阅读器，核心机制是自动抓取每篇文章原文，用 Mozilla Readability 加约 500 条降噪规则提取全文并转为 Markdown 存入本地 SQLite，而非仅展示 feed 摘要。在此全文基础上提供按需的 AI 摘要与翻译（Anthropic/Gemini/OpenAI，SSE 流式）、基于 MCP 工具的多轮对话、Meilisearch 全文搜索、PWA 离线阅读、Passkey/GitHub OAuth 认证与 RSS Bridge 自动发现。以单容器（Docker Compose）部署，AGPL-3.0 许可，运行时需常驻进程与本地磁盘，不支持 serverless/edge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每篇文章默认全文抓取：Readability + ~500 降噪规则转 Markdown 本地存储
- AI 摘要/翻译/对话基于全文而非 RSS 摘要，支持 Anthropic/Gemini/OpenAI 流式输出
- 暴露 MCP server，Claude Code 等 MCP 客户端可搜索与查询文章档案
- 自适应抓取调度：ETag/内容哈希三层变更检测与指数退避

## 适用场景

- 自托管一个不必跳出应用即可读全文的 RSS 阅读器
- 用 AI 摘要和翻译处理订阅的长篇文章
- 让 MCP 客户端对话式检索我的订阅文章档案
- 在 NAS 或树莓派上用 Docker 单容器部署阅读服务

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7:  Oksskolten (pronounced "ooks-SKOL-ten") — every article, full text, by default.
> L30: - **AI Summarization & Translation** — On-demand article processing via Anthropic, Gemini, or OpenAI with SSE strea
> L110: Miniflux and FreshRSS are excellent, mature projects. Oksskolten's focus is different: full-text extraction and AI

## 星数曲线

```mermaid
xychart-beta
    title "babarot/oksskolten 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 493 --> 520
    line [498, 495, 501, 504, 505, 507, 508, 509, 510, 512, 514, 515, 518, 518]
```

2026-11-02 498 → 2026-12-05 518（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3b1a1fa1c70f` · [字段定义](../../DATASET.md)*
