# KKonstantinov/markdown-for-agents

⭐ 37 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/KKonstantinov/markdown-for-agents) · [官网](https://markdown-for-agents.vercel.app) · 个人维护

**给 AI agent 用的 HTML 转 Markdown 库，减少 token 消耗**

运行时无关的 HTML→Markdown 转换库，附内容抽取模式（去除导航、广告、cookie 横幅等非正文元素）、去重选项与启发式 token 估算（可换 tiktoken）。提供 Express/Fastify/Hono/Next.js/SvelteKit 等框架中间件，通过 `Accept: text/markdown` 内容协商让 AI agent 拿到 Markdown 而浏览器照常拿 HTML。TypeScript 核心仅依赖 htmlparser2，另有零依赖 Python 版与 agent skill 安装入口。MIT 许可。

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

- 内容抽取模式自动剥离导航/广告/cookie 横幅
- 内容协商中间件：AI agent 发 `Accept: text/markdown` 即返回 Markdown
- 内置启发式 token 估算，支持自定义 tokenizer（tiktoken）
- npx audit CLI 可审计任意 URL 的 token/字节节省

## 适用场景

- 让编码 agent 以 Markdown 形式读取网页
- 给网站加中间件，向 AI agent 提供 token 高效的页面版本
- 评估某站点 HTML 转 Markdown 后的 token 节省

## 场景标签

`文档解析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Runtime-agnostic HTML to Markdown converter built for AI agents. One dependency, works everywhere.
> L92: Serve Markdown automatically when AI agents request it via `Accept: text/markdown`. Each middleware is a separate p
> L34: - **Framework middleware** — drop-in support for Express, Fastify, Hono, Next.js, SvelteKit, and any Web Standard s

## 星数曲线

```mermaid
xychart-beta
    title "KKonstantinov/markdown-for-agents 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-16", "2026-12-30"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-12-01 35 → 2026-12-30 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3d864441bc52` · [字段定义](../../DATASET.md)*
