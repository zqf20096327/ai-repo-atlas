# microsoft/playwright-mcp

⭐ 41,062 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**给 LLM 提供 Playwright 浏览器自动化能力的 MCP 服务器**

一个 MCP 服务器，通过 Playwright 让 LLM 与网页交互：基于结构化的无障碍快照而非截图或视觉模型，提供确定性工具调用。README 给出在约 20 种 MCP 客户端（VS Code、Cursor、Claude Code/Claude Desktop、Codex、Gemini CLI、Goose、Warp 等）中的接入配置，并列出 --browser、--caps、--cdp-endpoint、--headless、--codegen 等服务器参数。要求 Node.js 20+ 与任一 MCP 客户端。README 同时说明对编码 agent 场景，官方另提供 CLI+SKILLS 路线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 38,69 位贡献者
- 涨星:近 1 天 **+53**(自 20261016 起算)
- 安装:npm 包 `@playwright/mcp@latest` 月下载无数据
- 平台:WINDOWS · 协议:MCP

## 能力要点

- 基于 Playwright 无障碍树，无需视觉模型，纯结构化数据驱动
- 提供多种 MCP 客户端（VS Code/Cursor/Claude Code/Codex 等）的安装配置
- 支持 chrome/firefox/webkit/msedge 浏览器选择、CDP 连接与 headless 模式
- 支持 TypeScript/Python/Java/C# 代码生成与移动设备模拟

## 适用场景

- 让 MCP 客户端中的 LLM agent 操作网页完成自动化任务
- 探索性自动化或长期自主工作流中维持浏览器上下文
- 生成网页操作的自动化代码

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L15: - **Fast and lightweight**. Uses Playwright's accessibility tree, not pixel-based input.
> L21: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie or any other MCP client

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 39619 --> 41193
    line [39750, 39803, 39861, 39904, 39940, 39978, 40009, 40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40892, 40928, 40966, 40996, 41062]
```

2026-11-17 39,750 → 2026-12-16 41,062（+1,312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7664ca6caa13` · [字段定义](../../DATASET.md)*
