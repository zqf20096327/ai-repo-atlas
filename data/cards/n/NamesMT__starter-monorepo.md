# NamesMT/starter-monorepo

⭐ 193 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NamesMT/starter-monorepo) · [官网](https://starter-monorepo.isthe.top) · 个人维护

**含 LLM Chat 的全栈 Monorepo 启动模板**

一个带明确预设的 monorepo 启动模板，用于快速搭建全栈项目、多库多应用仓库或单 API 服务及其部署设施。内置 Nuxt 4 前端、Hono 主后端与可选 Convex 后端（驱动 AI Chat 组件）。提供 WorkOS AuthKit 认证样板、SST Ion 基础设施即代码、Cloudflare Workers/Wrangler 部署配置、spreadsheet-i18n 与 lingo.dev 的 AI 自动本地化，以及供 AI Agent（如 Roo Code）初始化改造仓库的 INIT_PROMPT.md。通过 pnpm 脚本构建与开发，AI Chat 支持 BYOK 接入 OpenAI/OpenRouter 等。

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

- 内置 LLM Chat：多 Agent、多用户实时协作、线程分支/冻结/分享
- BYOK 接入 OpenAI、OpenRouter 等提供商，并含自控计费的 hosted 模式
- AI 自动本地化：lingo.dev 驱动，pnpm run i18n 一条命令
- 附带 AI Agent 初始化提示文件 INIT_PROMPT.md 用于按需改造仓库

## 适用场景

- 快速启动一个含 AI 聊天功能的全栈自托管项目
- 与家人朋友分享链接即可共同与 Agent 对话
- 需要 Cloudflare Workers 或 Lambda 部署样板的 monorepo 工程
- 用 AI Agent 辅助初始化和定制仓库结构

## 场景标签

 · 领域:开发工具/项目模板

## 证据(README 行号)

> L12: This is an **opinionated, heavily tweaked** monorepo starter template to kick-start a project, whether its a fullst
> L44: #### AI / LLM Chat
> L118:  + 🤖 Initialization prompt for AI Agents to modify the monorepo according to your needs.

## 星数曲线

```mermaid
xychart-beta
    title "NamesMT/starter-monorepo 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-20", "2026-12-24"]
    y-axis "stars" 190 --> 194
    line [191, 192, 193, 193]
```

2026-11-25 191 → 2026-12-24 193（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `06a6ac13d10e` · [字段定义](../../DATASET.md)*
