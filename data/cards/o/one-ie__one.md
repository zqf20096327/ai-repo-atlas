# one-ie/one

⭐ 134 · Astro · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/one-ie/one) · [官网](https://template.one.ie) · 组织维护

**用自然语言与 Markdown 构建网站与 AI Agent 的开源模板与 CLI**

以 Astro 7/React 19/shadcn/ui/Tailwind 4 为基础的网站起步模板加一套 Agent 体系：Agent 是单个 Markdown 文件（含订阅事件与读取上下文），技能是含 SKILL.md 的文件夹，工作流是内嵌 JSON 图的 Markdown，支持八种步骤类型并允许人工审批；通过 @oneie/cli 的 create/init/push 命令创建、初始化并部署。默认可独立运行（本地 Better Auth + Cloudflare D1），也可经环境变量接入 ONE 后端获得聊天、CRM、统计等插件，部署到 Cloudflare Workers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent/技能/工作流均为 Markdown 与 TOML 文件，可在 PR 中审阅
- 工作流支持 trigger/tool/skill/agent/condition/human/delay/sell 八种步骤
- 提供 CLI（@oneie/cli）与 MCP 服务器（@oneie/mcp）供 Agent 工具调用
- 提供 llms.txt、CLAUDE.md、AGENTS.md 等 AI 就绪文件

## 适用场景

- 快速生成可部署到 Cloudflare 的博客、文档、商店或 SaaS 前端
- 用 Markdown 定义一组业务 Agent 与带人工审批的工作流
- 让 Claude Code/Cursor 通过 MCP 调用 ONE 的接收器工具

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A beautiful way to build high-performance websites, superfast, and the agents, skills and workflows that run them.
> L100: The site is half of ONE. The other half is `ai/`: the agents that run your business, the skills they use and the w
> L154: There are eight step kinds: `trigger`, `tool`, `skill`, `agent`, `condition`, `human`, `delay` and `sell`. `tool →

## 星数曲线

```mermaid
xychart-beta
    title "one-ie/one 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-29"]
    y-axis "stars" 133 --> 136
    line [135, 134, 134]
```

2026-11-30 135 → 2026-12-29 134（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9c467732b587` · [字段定义](../../DATASET.md)*
