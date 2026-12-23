# microsoft/playwright-mcp

⭐ 41,341 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/playwright-mcp) · [官网](https://www.npmjs.com/package/@playwright/mcp) · 组织维护

**给 LLM 客户端提供 Playwright 浏览器自动化能力的 MCP 服务器**

微软维护的 MCP 服务器，通过 Playwright 让 LLM 以结构化无障碍树快照操作网页，无需截图或视觉模型。支持 chrome/firefox/webkit/msedge 浏览器、CDP 端点连接、移动设备模拟、代码生成（typescript/python/java/csharp）、无头模式及主机/来源白名单等 40 余项配置。要求 Node.js 20+，通过 npx 以 stdio 形式接入各 MCP 客户端；另提供 CLI+SKILLS 路线供编码 agent 选择。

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

- 基于 Playwright 无障碍树的确定性浏览器操作，不依赖视觉模型
- 支持 chrome/firefox/webkit/msedge 与 CDP 端点、浏览器扩展接入
- 代码生成可选 typescript/python/java/csharp
- 40+ 命令行配置项及对应环境变量

## 适用场景

- 在 MCP 客户端（如 Claude Desktop、VS Code Copilot）中让 agent 自动操作网页
- 探索性浏览器自动化与自愈测试等需要持续浏览器上下文的工作流
- 以 iPhone/Pixel 设备模拟跑移动端页面任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright. This server en
> L7: This package provides MCP interface into Playwright. If you are using a **coding agent**, you might benefit from usi

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/playwright-mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39876 --> 41474
    line [40009, 40068, 40148, 40183, 40219, 40251, 40305, 40366, 40424, 40471, 40523, 40566, 40612, 40708, 40848, 40892, 40928, 40966, 40996, 41062, 41109, 41169, 41214, 41234, 41270, 41314, 41341]
```

2026-11-24 40,009 → 2026-12-23 41,341（+1,332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f0f27f353567` · [字段定义](../../DATASET.md)*
