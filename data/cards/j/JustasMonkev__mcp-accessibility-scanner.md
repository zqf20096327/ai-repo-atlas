# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码 Agent 对网页做无障碍审计的 MCP 服务器**

基于 axe-core 的 MCP 服务器，供 Claude Desktop/VS Code/Claude Code 等编码 Agent 调用：scan_page 运行 WCAG 2.0/2.1/2.2 自动检查并可生成标注截图，另有键盘焦点、屏幕阅读器树、文本间距、表单校验等审计工具，结果保存为 JSON 报告并附修复指引链接。通过 npm 全局安装、Docker 镜像或 VS Code CLI 接入，支持 stdio 与 HTTP 传输，并提供交互式 REPL 供终端手动调用。README 明确声明自动检查不能证明 WCAG 合规，仍需人工测试。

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

- scan_page 基于 axe-core 输出 WCAG 检查结果与修复指引，可保存标注截图
- 提供键盘操作、屏幕阅读器树、文本间距、表单校验等多类审计工具
- 审计结果保存为 JSON 报告；无生成的 HTML 报告面板
- 支持 npm/Docker/VS Code CLI/Bun 多种安装运行方式

## 适用场景

- 让编码 Agent 在开发流程中自动扫描页面的无障碍违规项
- 对本地运行的应用做键盘导航与焦点检查
- 生成可复审的 JSON 审计报告与标注截图

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: # MCP Accessibility Scanner 🔍
> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L25: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-22 59 → 2026-12-21 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aec90173a209` · [字段定义](../../DATASET.md)*
