# IchimaruGin728/Gins-Blog

⭐ 43 · Astro · MIT · 推送 2026-12-06 · [GitHub](https://github.com/IchimaruGin728/Gins-Blog) · [官网](https://blog.ichimarugin728.com) · 个人维护 · 中文 README

**面向开发者的边缘部署博客：Astro+Cloudflare 全栈，含 AI 搜索**

基于 Astro、Hono、Cloudflare Workers/D1/R2/KV 的边缘优先博客平台，提供 CMS 后台、OAuth 登录（GitHub/Google/Discord）、中英双语 i18n、RSS、PWA 与实时访问分析。AI 相关功能包括基于 Cloudflare Vectorize 与 Workers AI 的语义搜索（768 维向量、中英文），以及通过 MCP Server 将 Claude Desktop、OpenClaw、Cursor 等客户端接入博客，实现对话式草稿、流量分析与评论审核。部署依赖 Cloudflare 账号与 Wrangler CLI，提供引导脚本自动创建 D1/KV/R2 资源。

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

- Cloudflare Vectorize + Workers AI 的中英文语义搜索
- 内置 Edge-First MCP Server，可接入 Claude Desktop/OpenClaw/Cursor 作为 Headless CMS
- OAuth 登录与会话管理，管理路由支持 Cloudflare Access
- 引导脚本自动创建 D1/KV/R2 资源并写入配置

## 适用场景

- 搭建运行在 Cloudflare 边缘节点上的个人博客
- 通过对话客户端直接起草和管理博客文章
- 为中英文双语内容提供语义搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L18: **A high-performance, edge-first blog platform built with modern web technologies**
> L86: - **Semantic Search** - Cloudflare Vectorize + Workers AI for intelligent content discovery
> L121: **Gins Blog is not just a static site; it is a fully compliant Agentic Interface via the Model Context Protocol (M

## 星数曲线

```mermaid
xychart-beta
    title "IchimaruGin728/Gins-Blog 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-25", "2026-12-03", "2026-12-07"]
    y-axis "stars" 39 --> 44
    line [40, 42, 41, 42, 43, 43]
```

2026-11-07 40 → 2026-12-07 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `528914a757ae` · [字段定义](../../DATASET.md)*
