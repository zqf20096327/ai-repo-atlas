# vpv-group/dream-starter-kit

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/vpv-group/dream-starter-kit) · [官网](https://meetdream.com/) · 组织维护

**全栈应用起步套件：Next.js+Expo 共用 Supabase 后端**

一个 Turborepo monorepo 形式的 clone-and-ship 起步套件，包含共享同一 Supabase 后端（Postgres、Auth、RLS、Storage、Edge Functions）的 Next.js 网页应用与 Expo 移动应用。内置认证（邮箱/OAuth）、提醒 CRUD 参考实现、Payload CMS v3 内容后台、Stripe 计费核心、经 Vercel AI Gateway 接入 Claude 的限流 AI 助手、Expo 推送，以及一个远程 MCP 服务器用于以自然语言管理 CMS 和推送。提供一键部署到 Vercel、npm create 脚手架与模块安装命令，CI 覆盖 typecheck/lint/Vitest/Playwright 等质量门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一套 react-query hooks 同时驱动 web 与 native 的数据层
- Stripe 计费核心（计划/优惠券/权益/幂等 webhook）预装
- 远程 MCP 服务器：OAuth 2.1、staff-only，供 Claude/ChatGPT/Cursor 管理 CMS 与推送
- pnpm mod add 一条命令安装可插拔模块

## 适用场景

- 快速起步一个带订阅计费的 SaaS 产品
- 一套代码同时产出网页端和 iOS/Android 应用
- 用 AI 编码助手按 CLAUDE.md 配方逐个添加功能

## 场景标签

 · 领域:软件开发/应用脚手架

## 证据(README 行号)

> L5: A clone-and-ship starter: one **Turborepo** monorepo shipping a **Next.js web app**
> L46: - **AI assistant** — Vercel AI SDK v6 → Claude through the AI Gateway, behind an
> L50: - **A remote MCP server** — connect Claude, ChatGPT, Cursor, or any MCP client to

## 星数曲线

```mermaid
xychart-beta
    title "vpv-group/dream-starter-kit 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-30"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-01 11 → 2026-12-30 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0dc200a7e582` · [字段定义](../../DATASET.md)*
