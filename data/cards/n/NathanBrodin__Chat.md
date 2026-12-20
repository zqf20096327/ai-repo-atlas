# NathanBrodin/Chat

⭐ 26 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/NathanBrodin/Chat) · [官网](https://chat.brodin.dev) · 个人维护

**AI 对话式个人作品集：访客向聊天机器人提问了解作者**

作者将个人作品集网站重构为聊天对话形式，由 AI 回答访客关于其本人的问题。基于 TanStack Start 与 Vercel AI SDK 构建，支持流式 markdown 渲染、工具调用（GitHub 仓库查询、网页抓取、web 搜索、向用户提问的问卷）、Upstash Redis 按 IP 限流、Drizzle ORM + Neon PostgreSQL 持久化，并提供 llms.txt、sitemap 等机器可读 SEO 端点。部署需配置 OpenRouter API key、Upstash Redis 与 Neon 数据库，README 明示公开路由会消耗作者自己的 OpenRouter 额度并给出限流与安全建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式聊天 + 工具调用：GitHub 查询、web fetch（带 SSRF 防护）、web 搜索、human-in-the-loop 问卷
- 按 IP 滑动窗口限流（5 次/30 秒、50 次/天）与花费上限建议
- Drizzle ORM + Neon PostgreSQL 持久化聊天记录
- 提供 /llms.txt、JSON-LD、markdown 内容协商等机器可读接口

## 适用场景

- 把个人作品集改成可对话的 AI 问答页面
- 参考其架构搭建带工具调用与限流的 Next/TanStack 聊天应用
- 为站点生成 llms.txt 等 AI 可读索引

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: It’s my portfolio, reimagined as a chat conversation, answered by AI.
> L113: - src/routes/api/chat/route.ts rate-limits by IP with Upstash, then streams responses with `streamText` behind a T
> L115: - src/lib/chat/agent/nathan.ts defines the `ToolLoopAgent` — model, instructions, and step limit — and wires in th

## 星数曲线

```mermaid
xychart-beta
    title "NathanBrodin/Chat 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-21 26 → 2026-12-20 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2121f65d81b8` · [字段定义](../../DATASET.md)*
