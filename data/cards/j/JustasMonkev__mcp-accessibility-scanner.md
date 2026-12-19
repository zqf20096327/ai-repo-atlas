# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码 Agent 对网页执行 axe 无障碍审计的 MCP 服务器**

基于 axe-core 的 MCP 服务器，供编码 Agent（Claude Code、Claude Desktop、VS Code 等）调用：扫描页面 WCAG 2.0/2.1/2.2 违规项、执行键盘焦点检查、读取浏览器无障碍树、检查文本间距，并保存 JSON 报告与带标注的整页截图。通过 npm 全局安装或 Docker 镜像运行，以 stdio 或 HTTP 方式接入 MCP 客户端，另提供终端交互 REPL 与浏览器扩展连接模式。README 声明自动检查不能替代人工测试与 WCAG 合规认证，也不使用真实读屏器。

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

- scan_page/audit_keyboard/audit_screen_reader 等工具覆盖自动审计、键盘操作、无障碍树与文本间距检查
- 支持标注截图输出与 JSON 审计报告保存
- npm、Docker 镜像、Docker Compose 与 VS Code CLI 多种安装方式
- 交互 REPL 模式可在终端直接调用工具，输出过滤终端控制字符

## 适用场景

- 让编码 Agent 在开发流程中自动运行网页无障碍检查
- 批量生成带修复建议的 JSON 审计报告供团队复查
- 在终端用交互模式手动执行键盘与读屏树审计

## 场景标签

 · 领域:开发者工具/无障碍测试

## 证据(README 行号)

> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L25: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:
> L169: When launched without a subcommand, the process starts an MCP server that communicates over stdio. This is the mod

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-20 59 → 2026-12-19 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ce5b67ff5da1` · [字段定义](../../DATASET.md)*
