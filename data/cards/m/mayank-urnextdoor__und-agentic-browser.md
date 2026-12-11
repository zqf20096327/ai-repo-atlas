# mayank-urnextdoor/und-agentic-browser

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/mayank-urnextdoor/und-agentic-browser) · 个人维护

**为 AI agent 提供分引擎降成本的浏览器层与模型外安全策略**

面向 AI agent 的浏览器层：每页先以纯 HTTP+HTML 解析的 lite 引擎渲染，按需升级到 Obscura、Lightpanda、远程 CDP 或 Chromium，并输出带稳定元素引用的紧凑快照。安全规则（SSRF/DNS pinning、taint guard、任务范围、审计日志、敏感操作人工确认）在代码层而非模型层执行。以 MCP server（stdio/HTTP）、TypeScript 库、CLI 及面向 Puppeteer/Playwright 的 CDP 端点四种形态提供，要求 Node ≥22.12，尚未发布到 npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按页选择最低成本引擎的分级路由，含 --explain 逐步说明
- 带稳定元素引用的紧凑快照，支持 diff 模式与 token 预算
- SSRF、敏感操作确认（single-use token/MCP elicitation/本地视图）在模型外强制执行
- MCP server、TypeScript 库、CLI、策略 CDP 端点四种接入形态

## 适用场景

- 让 MCP 客户端（如 Claude Code）安全地抓取和操作网页
- 为 agent 提供低 token 消耗的页面快照
- 给 Puppeteer/Playwright 流量前置网络策略与确认门控

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10:  A browser layer for AI agents: the cheapest engine that renders each page, compact snapshots with stable refs, and
> L14: Every page is treated as hostile, and so is the model's judgement once it has read one. Network rules, secret handl

## 星数曲线

```mermaid
xychart-beta
    title "mayank-urnextdoor/und-agentic-browser 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e7191348166d` · [字段定义](../../DATASET.md)*
