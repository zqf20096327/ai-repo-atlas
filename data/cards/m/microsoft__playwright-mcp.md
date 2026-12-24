# microsoft/playwright-mcp

⭐ 41,377 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**为 LLM 客户端提供 Playwright 浏览器自动化能力的 MCP 服务器**

微软维护的 Model Context Protocol 服务器，基于 Playwright 让 LLM 通过结构化可访问性树操作网页，无需截图或视觉模型。README 给出约 20 种 MCP 客户端（VS Code、Cursor、Claude Desktop、Codex、Gemini CLI 等）的接入配置方式，支持 npx 一行安装；另列出 CLI+SKILLS 路线作为面向编码代理的替代方案。提供丰富的启动参数：浏览器通道选择、CDP 端点、headless、移动设备模拟、代码生成语言（TypeScript/Python/Java/C#）、来源白名单/黑名单与文件访问限制等。要求 Node.js 20 以上。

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

- 基于可访问性树的结构化操作，无需视觉模型
- 支持约 20 种 MCP 客户端的一键/配置接入
- 支持 CDP 端点连接、移动设备模拟与多语言代码生成
- 提供来源白名单/黑名单与文件系统访问限制参数

## 适用场景

- 让 Claude/Cursor 等代理通过 MCP 操控浏览器完成网页任务
- 为自动化工作流接入持久浏览器上下文
- 在受限环境中通过 headless 与来源白名单控制浏览器行为

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L7: This package provides MCP interface into Playwright. If you are using a **coding agent**, you might benefit from usi
> L20: - Node.js 20 or newer

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39938 --> 41507
    line [40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40892, 40928, 40966, 40996, 41062, 41109, 41169, 41214, 41234, 41270, 41314, 41341, 41377]
```

2026-11-25 40,068 → 2026-12-24 41,377（+1,309）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0ac0b562f176` · [字段定义](../../DATASET.md)*
