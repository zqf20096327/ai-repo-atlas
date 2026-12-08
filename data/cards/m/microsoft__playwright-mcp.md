# microsoft/playwright-mcp

⭐ 40,612 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**让 LLM 通过 MCP 协议自动化操作浏览器的服务器**

微软官方维护的 MCP 服务器，基于 Playwright 提供浏览器自动化能力：通过结构化无障碍快照让 LLM 与网页交互，不依赖截图或视觉模型。README 说明其定位与 Playwright CLI+SKILLS 的分工（MCP 适合需要持续浏览器状态的 agentic 流程），要求 Node.js 20+ 与任意 MCP 客户端，逐一给出 VS Code、Cursor、Claude Desktop 等十余种客户端的接入配置，并提供约 30 个命令行参数（浏览器选择、无头模式、CDP 连接、文件访问限制等）。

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

- 基于无障碍树的结构化交互，无需视觉模型
- 提供十余种 MCP 客户端（VS Code/Cursor/Claude Desktop/Goose 等）的接入配置
- 约 30 个配置参数：浏览器通道、headless、CDP 端点、文件访问隔离等
- README 区分 MCP 与 Playwright CLI+SKILLS 两种使用路径

## 适用场景

- 让 Claude Desktop/Cursor 等 MCP 客户端代为浏览和操作网页
- 为需要持续浏览器上下文的自主工作流提供页面交互工具
- 在无视觉模型的情况下对页面做确定性自动化操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L21: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Grok, Junie or any other MCP client
> L7: This package provides MCP interface into Playwright. If you are using a **coding agent**, you might benefit from usi

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 38383 --> 40814
    line [38585, 39338, 39510, 39567, 39608, 39645, 39685, 39750, 39803, 39861, 39904, 39940, 39978, 40009, 40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40612]
```

2026-11-07 38,585 → 2026-12-08 40,612（+2,027）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `52afaecaf728` · [字段定义](../../DATASET.md)*
