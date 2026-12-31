# spidra-io/spidra-js

⭐ 13 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/spidra-io/spidra-js) · [官网](https://spidra.io/) · 组织维护

**Spidra 官方 Node.js SDK：搜索、抓取与爬取网页为 LLM 就绪数据**

面向 Node.js 开发者的 Spidra 官方 SDK，封装网页搜索、页面抓取、浏览器操作、批量处理与整站爬取五类能力，结果以结构化数据或干净 markdown 返回，可直接进入 LLM 管道。搜索支持 web/news/images/videos/research/developer 六类来源，抓取支持 JSON Schema 或 Zod 约束的 AI 提取、截图、地理代理与登录会话。服务为云端 API，需在 app.spidra.io 获取 API key，按 credits 计费。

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

- 六类搜索来源（含 arXiv/PubMed 学术源与 GitHub 开发者源）
- JSON Schema/Zod 约束的结构化 AI 提取，缺失字段返回 null
- 支持整页截图、地理代理路由与 cookie 登录态抓取
- search/scrape 均提供 start*/get* 手动作业轮询控制

## 适用场景

- 为 RAG 或 LLM 管道批量抓取网页并转成 markdown
- 按 Schema 从商品页、招聘页提取结构化字段
- 聚合搜索新闻、学术论文与 GitHub issue

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: This is the official Node.js SDK for Spidra. It searches the web, scrapes pages, runs browser actions, batch-process
> L5: Every result comes back as structured data, clean markdown ready to feed into an LLM pipeline, your own systems and 

## 星数曲线

```mermaid
xychart-beta
    title "spidra-io/spidra-js 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `920c0035be78` · [字段定义](../../DATASET.md)*
