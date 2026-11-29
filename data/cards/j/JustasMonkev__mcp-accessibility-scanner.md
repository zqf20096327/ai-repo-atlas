# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编程 agent 对网页执行无障碍审计的 MCP 服务器**

基于 axe-core 的 MCP 服务器，供 Claude Desktop、VS Code、Claude Code 等客户端调用：提供 scan_page、audit_keyboard、audit_screen_reader、audit_text_spacing 等工具，执行 WCAG 2.0/2.1/2.2 检查、键盘焦点测试与可访问性树检查，保存 JSON 报告并可生成标注截图。以 npm 包与预构建 Docker 镜像分发，支持 stdio、HTTP、REPL 与浏览器扩展四种运行方式。README 明确声明自动检查不能证明 WCAG 合规，仍需人工测试；audit_screen_reader 不使用真实读屏软件。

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

- axe-core 自动检查 WCAG 2.0/2.1/2.2 A/AA/AAA 级标准
- 生成 JSON 审计报告与标注截图，附修复指引
- 键盘焦点检查与浏览器可访问性树审计
- 提供 npm、Docker 镜像与源码构建多种安装方式

## 适用场景

- 在编程 agent 中对本机运行的应用做自动化无障碍检查
- 生成可复现的无障碍审计报告供团队复查
- 通过键盘与可访问性树测试页面交互可用性

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L11: ## Quickstart: connect your coding agent
> L156: When launched without a subcommand, the process starts an MCP server that communicates over stdio. This is the mod

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 56 --> 60
    line [59, 57, 59, 59]
```

2026-10-27 59 → 2026-11-29 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `168a390e334d` · [字段定义](../../DATASET.md)*
