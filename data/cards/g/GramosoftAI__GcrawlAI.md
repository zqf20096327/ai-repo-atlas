# GramosoftAI/GcrawlAI

⭐ 60 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/GramosoftAI/GcrawlAI) · [官网](https://gcrawlai.com) · 组织维护

**为 LLM/RAG 管道抓取网站并输出干净 Markdown 的爬虫引擎**

开源网页抓取与爬取引擎，面向 AI Agent、LLM 与 RAG 管道：通过无头 Chromium（CDP 层）渲染动态页面，内置反爬隐蔽模式（针对 Cloudflare Turnstile、DataDome）、住宅代理轮换、Fit-Markdown 正文抽取（自称最高削减 82% token）、整站离线打包 ZIP、站点链接映射，以及 Celery+Redis 分布式抓取与 WebSocket 实时进度。提供云 API（每月 50 次免费请求）与基于 FastAPI/Redis/PostgreSQL 的自托管两种使用方式，并原生支持 MCP 接入 Claude Desktop、Cursor 等 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fit-Markdown 引擎剔除导航/广告/页脚，输出面向 LLM 上下文的干净 Markdown 与结构化 JSON
- CDP 层反爬隐蔽：消除 navigator.webdriver 标记、伪造 canvas/WebGL 指纹、住宅代理轮换
- 原生 MCP 支持（@gcrawlai/mcp-server），可接入 Claude Desktop/Cursor/Windsurf 等
- 整站离线打包为 ZIP，支持气隙环境归档与微调数据快照

## 适用场景

- 把动态网站转成 Markdown 喂给 RAG 向量库
- 为 AI 编程助手配置网络抓取 MCP 工具
- 下载整站做离线归档或微调数据集快照
- 自托管分布式爬取并实时监控进度

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L11:  The Developer-First Web Scraping & Crawling Engine for AI Agents, LLMs & RAG Pipelines
> L35:  Turn any dynamic website or entire domain into clean, token-efficient Markdown or structured JSON for LLM context 
> L263: Both! GcrawlAI is 100% open-source under the MIT License and can be deployed freely on your own infrastructure usi

## 星数曲线

```mermaid
xychart-beta
    title "GramosoftAI/GcrawlAI 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 58 --> 62
    line [60, 61, 60, 59, 60, 60]
```

2026-11-25 60 → 2026-12-24 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5f2b9f0ee3f7` · [字段定义](../../DATASET.md)*
