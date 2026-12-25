# NamesMT/starter-monorepo

⭐ 193 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NamesMT/starter-monorepo) · [官网](https://starter-monorepo.isthe.top) · 个人维护

**AI-ready 全栈 monorepo 起始模板，内置 LLM Chat 与多端骨架**

基于 Turborepo 的 monorepo 起始模板，面向需要快速起步全栈项目的开发者：前端为 Nuxt 4（默认 SSG），主后端为 Hono（serverless 兼容，可部署至 Cloudflare Workers 等），另含可选的 Convex 后端用于驱动 LLM Chat。内置 WorkOS AuthKit 认证样板、Hono RPC 端到端类型与 OpenAPI/Scalar、SST 基础设施即代码（可选）、spreadsheet-i18n 与 lingo.dev 的 AI 自动本地化。定位为个人自托管与家庭/朋友小组使用，优先免费云方案。LLM Chat 使用轮询而非 SSE 做流式恢复以简化托管要求；Convex 演示定时任务会每日清空聊天数据，实际使用前需移除。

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

- LLM Chat 支持 hosted provider 控制计费，及 BYOK 接入 OpenAI/OpenRouter 等提供商
- 多 Agent、多用户实时协作聊天，支持线程分支、冻结、分享与断线恢复
- pnpm run init 一键初始化，并附 AI Agent 初始化提示词 INIT_PROMPT.md 按需改造仓库
- lingo.dev 驱动的 AI 自动本地化，spreadsheet-i18n 管理多语言数据

## 适用场景

- 以此模板起步一个带前后端与基础设施配置的全栈项目
- 自托管一个供家人朋友共用的 LLM 聊天站
- 需要端到端类型与 OpenAPI 文档的 Hono + Nuxt 项目骨架
- 通过 AI Agent 按自身需求调整 monorepo 结构

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: This is an **opinionated, heavily tweaked** monorepo starter template to kick-start a project, whether its a fullst
> L59:  A simple & friendly LLM Chat system, but still packing some powers, featuring:
> L62:  * Supports other add-in **BYOK** providers, like `OpenAI`, `OpenRouter`,...

## 星数曲线

```mermaid
xychart-beta
    title "NamesMT/starter-monorepo 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-20", "2026-12-25"]
    y-axis "stars" 190 --> 194
    line [191, 192, 193, 193]
```

2026-11-26 191 → 2026-12-25 193（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `857dde17830f` · [字段定义](../../DATASET.md)*
