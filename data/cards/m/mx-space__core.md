# mx-space/core

⭐ 572 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mx-space/core) · 个人维护 · 中文 README

**个人博客与创作者网站的 AI 无头 CMS 服务器**

Mix Space 是面向个人博客、创作者主页与内容网站的无头 CMS 的 monorepo，包含核心服务器（NestJS + Fastify + PostgreSQL + Redis）、React 管理后台、原生 iOS 客户端、Rust 推送中继与共享 SDK。AI 部分提供 AI 摘要、翻译、内容审核及写作工作流，并有共享 AI 契约包（SSE 事件类型）。提供 corepack + pnpm 的源码安装路径，运维细节在各应用子 README 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心服务器为 AI 无头 CMS（NestJS + Fastify + PostgreSQL + Redis）
- AI 摘要、翻译、审核与写作工作流，@mx-space/ai 共享 SSE 契约
- monorepo 同时交付管理后台、iOS 客户端与 Rust 推送中继
- 提供类型化前端 SDK @mx-space/api-client 与内容管理 CLI（mxs）

## 适用场景

- 搭建个人博客或创作者主页的内容管理后台
- 为博客文章生成 AI 摘要与翻译
- 配合前端（Yohaku/Shiro）与推送中继组成完整站点

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L18: Mix Space is an AI-powered, headless CMS for personal blogs, creator homepages, and
> L35: |`apps/core`|`@mx-space/core`|The heart of the stack — AI-powered headless CMS server (NestJS + Fastify + PostgreSQ
> L49: |`packages/ai`|`@mx-space/ai`|Shared AI contracts (SSE event unions) for server and clients.|

## 星数曲线

```mermaid
xychart-beta
    title "mx-space/core 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 568 --> 574
    line [569, 570, 572, 573, 572, 573, 572, 572]
```

2026-11-27 569 → 2026-12-26 572（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `14966bc198da` · [字段定义](../../DATASET.md)*
