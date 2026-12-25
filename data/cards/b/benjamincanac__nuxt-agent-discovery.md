# benjamincanac/nuxt-agent-discovery

⭐ 20 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/benjamincanac/nuxt-agent-discovery) · [官网](https://nuxt-agent-discovery.vercel.app) · 个人维护

**让 Nuxt 文档站点对 AI agent 可读可发现的模块**

一个 Nuxt 模块，为文档站点提供面向 AI agent 的内容协商与发现文档：按 Accept 头/User-Agent（RFC 9110 q 值解析）在 HTML 与 markdown 表示间协商，生成 /raw 原始 markdown 路由、/.well-known/api-catalog（RFC 9727）、/sitemap.md、Agent Skills 与 robots.txt AI 策略；支持 Vercel Build Output 边缘协商与 Nitro 中间件，内容适配器默认内置 @nuxt/content，并桥接 nuxt-llms 提供 llms.txt 所需内容。安装后零配置即可在已有 @nuxt/content 与 nuxt-llms 的项目工作。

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

- Accept/User-Agent markdown 内容协商，含 RFC 9110 q 值解析
- /.well-known/api-catalog（RFC 9727）、MCP server card 与 Agent Skills 端点
- 可插拔内容适配器（@nuxt/content 内置）与 nuxt-llms 桥接
- Vercel 边缘协商 + Nitro 中间件，预渲染 twin URL

## 适用场景

- 让文档站对 AI agent 直接输出 markdown 版页面
- 为站点生成 llms.txt、api-catalog 等发现文档
- 按 robots.txt 精确控制哪些 agent 可抓取内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Markdown content negotiation, CDN-level rewrites, and discovery documents for AI agents on Nuxt documentation sites.
> L18: - `/.well-known/api-catalog` (RFC 9727), an optional MCP server card, and Agent Skills under `/.well-known/skills/`

## 星数曲线

```mermaid
xychart-beta
    title "benjamincanac/nuxt-agent-discovery 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-18", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a38bc12db94e` · [字段定义](../../DATASET.md)*
