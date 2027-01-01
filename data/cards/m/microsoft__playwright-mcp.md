# microsoft/playwright-mcp

⭐ 41,720 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**供 LLM/MCP 客户端调用 Playwright 浏览器自动化的 MCP 服务器**

基于 Playwright 的 Model Context Protocol 服务器，使 LLM 能通过结构化可访问性快照与网页交互，不依赖截图或视觉模型。README 给出 20 余个 MCP 客户端（VS Code、Cursor、Claude Desktop、Gemini CLI、Warp 等）的接入配置，并提供 --browser、--headless、--cdp-endpoint、--caps 等运行参数。要求 Node.js 20 及以上；面向编码 agent 场景另提供 CLI+SKILLS 路径（token 效率更高），MCP 适合需要持久浏览器状态的长时自动化流程。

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

- 基于可访问性树的结构化交互，无需视觉模型
- 支持 chrome/firefox/webkit/msedge 等浏览器后端与 CDP 端点接入
- 提供 20+ 个 MCP 客户端（VS Code/Cursor/Claude Code 等）的配置示例
- 支持 vision/pdf/devtools 附加能力与移动设备模拟

## 适用场景

- 让 MCP 客户端中的 AI agent 自动化操作网页
- 对长期运行流程保持浏览器上下文的自主工作流
- 自愈式测试与探索性浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L21: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie or any other MCP client
> L280: Playwright MCP server supports following arguments. They can be provided in the JSON configuration above, as a par

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40231 --> 41855
    line [40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40892, 40928, 40966, 40996, 41062, 41109, 41169, 41214, 41234, 41270, 41314, 41341, 41377, 41427, 41460, 41490, 41533, 41690, 41720]
```

2026-12-02 40,366 → 2027-01-01 41,720（+1,354）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `022144645954` · [字段定义](../../DATASET.md)*
