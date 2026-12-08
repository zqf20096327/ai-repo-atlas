# KKonstantinov/markdown-for-agents

⭐ 36 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/KKonstantinov/markdown-for-agents) · [官网](https://markdown-for-agents.vercel.app) · 个人维护

**面向 AI agent 的 HTML 转 Markdown 库：降低 token 消耗**

一个运行时无关的 HTML 转 Markdown 转换库，内置内容抽取模式可剥离导航、广告、cookie 横幅等非正文元素，输出 token 占用更少的 Markdown；提供启发式 token 估算（可替换为 tiktoken）、自定义转换规则、内容去重选项。通过 Express/Fastify/Hono/Next.js/SvelteKit 等中间件，在客户端发送 Accept: text/markdown 时自动返回 Markdown，并支持 Vary/ETag 等 HTTP 缓存头。提供 npm 与 pip 双发行渠道及 agent 技能安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置内容抽取模式，剥离 nav/footer/广告/cookie 横幅等元素
- 中间件按 Accept: text/markdown 做内容协商，自动返回 Markdown
- 启发式 token 估算，支持接入自定义 tokenizer
- 单依赖 htmlparser2，支持 Node.js/Bun/Deno/Workers/浏览器等多运行时

## 适用场景

- 让 AI agent 以 Markdown 形式读取网页，减少 token 消耗
- 为网站添加对 agent 请求的 Markdown 响应中间件
- 审计某个 URL 转换为 Markdown 后的 token/字节节省量
- 自定义 HTML 元素的 Markdown 转换规则

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Runtime-agnostic HTML to Markdown converter built for AI agents. One dependency, works everywhere.
> L33: - **Content extraction** — strip nav, footer, ads, sidebars, cookie banners automatically
> L92: Serve Markdown automatically when AI agents request it via `Accept: text/markdown`. Each middleware is a separate p

## 星数曲线

```mermaid
xychart-beta
    title "KKonstantinov/markdown-for-agents 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-12-02", "2026-12-08"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-08 34 → 2026-12-08 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a9da633941b5` · [字段定义](../../DATASET.md)*
