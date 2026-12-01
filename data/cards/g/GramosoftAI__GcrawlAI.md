# GramosoftAI/GcrawlAI

⭐ 60 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/GramosoftAI/GcrawlAI) · [官网](https://gcrawlai.com) · 组织维护

**把任意网站抓取为 LLM 可用 Markdown/JSON 的爬虫引擎**

面向 AI Agent、LLM 与 RAG 流水线的网页抓取与爬取引擎：通过无头 Chromium 与反检测（Cloudflare Turnstile、DataDome 等）、住宅代理轮换抓取动态网站，输出清理后的 Markdown 与结构化 JSON，含站点离线打包为 ZIP、登录态同步、域名链接映射与 Celery+Redis 分布式架构。采用 MIT 许可可自托管（FastAPI/Celery/Redis/PostgreSQL），另提供托管云 API（每月 50 次免费请求，$19/万次计费）与 MCP 接入 Claude Desktop/Cursor 等。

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

- Fit-Markdown 引擎剥离导航/广告/页脚等模板内容以缩减 token 占用
- Chrome DevTools Protocol 层反检测与住宅代理池轮换
- 离线网站打包：整站 CSS/字体/图片/脚本打包为 ZIP
- MCP Server 接入 Claude Desktop、Cursor、Windsurf 等

## 适用场景

- 为 RAG 向量库抓取并清洗网页正文
- 给 AI Agent 提供实时网页抓取工具（MCP/自定义 tool）
- 整站打包离线归档或用于微调数据快照

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11:  The Developer-First Web Scraping & Crawling Engine for AI Agents, LLMs & RAG Pipelines
> L249: Both! GcrawlAI is 100% open-source under the MIT License and can be deployed freely on your own infrastructure usi

## 星数曲线

```mermaid
xychart-beta
    title "GramosoftAI/GcrawlAI 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 58 --> 61
    line [59, 60, 59, 60, 60]
```

2026-10-29 59 → 2026-12-01 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cff337c372d4` · [字段定义](../../DATASET.md)*
