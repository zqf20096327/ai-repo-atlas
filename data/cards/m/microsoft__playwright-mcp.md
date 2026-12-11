# microsoft/playwright-mcp

⭐ 40,848 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**为 MCP 客户端提供浏览器自动化能力的 Playwright server**

一个基于 Playwright 的 Model Context Protocol（MCP）服务器，通过结构化可访问性快照让 LLM 与网页交互，不依赖截图或视觉模型。支持 chrome/firefox/webkit/msedge 等浏览器、headless 模式、CDP 端点连接、移动设备模拟、代码生成（TypeScript/Python/Java/C#）及能力扩展（vision/pdf/devtools）。README 给出针对 VS Code、Cursor、Claude Code、Codex、Gemini CLI 等约 20 种 MCP 客户端的接入配置方式，要求 Node.js 20 以上。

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

- 基于 Playwright 可访问性树的结构化交互，无需视觉模型
- 提供约 20 种 MCP 客户端（VS Code/Cursor/Claude Code/Codex 等）的接入配置
- 支持浏览器选择、CDP 连接、设备模拟与 headless/headed 模式
- 可生成 TypeScript/Python/Java/C# 代码，支持 vision/pdf/devtools 能力扩展

## 适用场景

- 让 MCP 客户端中的 LLM 自动操作和读取网页
- 为自动化流程编写浏览器操作的代码脚本
- 在长时运行的工作流中维持持续的浏览器上下文

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L11: - **MCP**: MCP remains relevant for specialized agentic loops that benefit from persistent state, rich introspectio
> L21: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie or any other MCP client

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 39439 --> 40976
    line [39567, 39608, 39645, 39685, 39750, 39803, 39861, 39904, 39940, 39978, 40009, 40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40848]
```

2026-11-12 39,567 → 2026-12-11 40,848（+1,281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `43dfc05a9533` · [字段定义](../../DATASET.md)*
