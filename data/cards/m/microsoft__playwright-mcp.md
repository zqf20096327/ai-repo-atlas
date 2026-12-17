# microsoft/playwright-mcp

⭐ 41,169 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**给 LLM 提供浏览器自动化能力的 MCP 服务器**

基于 Playwright 的 Model Context Protocol 服务器，让 LLM 通过结构化无障碍快照与网页交互，无需截图或视觉模型。README 列出与 Amp、Antigravity、Claude Code/Desktop、Cline、Codex、Copilot、Cursor、Factory、Gemini CLI、Goose、Grok、Junie、Kiro、LM Studio、opencode、Qodo Gen、VS Code、Warp、Windsurf 等 MCP 客户端的接入配置。依赖 Node.js 20+，通过 npx 运行，并提供 --browser、--headless、--codegen、CDP 连接等配置参数。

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

- 通过无障碍树（accessibility tree）驱动浏览器，不依赖视觉模型
- 支持 chrome/firefox/webkit/msedge 浏览器与 CDP 端点连接
- 提供 codegen 代码生成（typescript/python/java/csharp）与移动设备模拟
- 列出十余种 MCP 客户端的标准接入配置

## 适用场景

- 让 MCP 客户端中的 agent 操作网页完成自动化流程
- 探索性自动化与自愈测试等需要持续浏览器上下文的 agentic 流程
- 在受限上下文预算下用结构化快照代替截图交互

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L20: - Node.js 20 or newer
> L21: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie or any other MCP client

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 39673 --> 41239
    line [39803, 39861, 39904, 39940, 39978, 40009, 40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40892, 40928, 40966, 40996, 41062, 41109]
```

2026-11-18 39,803 → 2026-12-17 41,109（+1,306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5ea95fed94d0` · [字段定义](../../DATASET.md)*
