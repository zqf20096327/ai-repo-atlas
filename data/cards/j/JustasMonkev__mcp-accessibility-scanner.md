# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码 Agent 对网页执行无障碍审计的 MCP 服务器**

基于 axe-core 的 MCP 服务器，供 Claude Desktop/VS Code/Claude Code 等编码 Agent 调用：可导航页面、执行 WCAG 2.0/2.1/2.2 自动检查、键盘焦点测试、可访问性树审计、文本间距检查，并保存带修复建议的 JSON 报告与标注截图。提供 stdio/交互式 REPL/浏览器扩展三种运行模式，支持 npm 全局安装、Docker 镜像（含 Chromium）与源码构建。README 明确声明自动检查不能证明 WCAG 合规，仍需人工无障碍测试；无生成的 HTML 报告面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scan_page 可生成标注 PNG 截图并返回带 JSON 节点详情与修复链接的检查结果
- 覆盖 WCAG 2.0/2.1/2.2 (A/AA/AAA) 自动检查与键盘、表单校验、屏幕阅读器树审计
- 支持 MCP stdio、interactive REPL、浏览器扩展三种 CLI 模式与移动设备模拟
- 提供 Docker 镜像（预装 Chromium）、VS Code 一键配置与 Compose 部署

## 适用场景

- 在编码 Agent 工作流中对我开发的网页自动跑无障碍检查
- 生成带标注截图与修复建议的审计报告供团队评审
- 本地开发时用键盘导航与表单校验审计定位交互问题

## 场景标签

 · 领域:开发者工具/网页无障碍

## 证据(README 行号)

> L3: Accessibility checks inside your coding agent: axe scans, keyboard-focus checks and repeatable reports.
> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L156: When launched without a subcommand, the process starts an MCP server that communicates over stdio. This is the mod

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 56 --> 60
    line [57, 59, 59]
```

2026-11-07 57 → 2026-12-07 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `de75e59ca50c` · [字段定义](../../DATASET.md)*
