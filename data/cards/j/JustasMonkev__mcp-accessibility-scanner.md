# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**供编程 agent 调用的网页无障碍审计 MCP 服务器**

一个基于 axe-core 的 MCP 服务器，让编程 agent（如 Claude Desktop、VS Code、Claude Code）对网页执行无障碍审计：运行 axe 扫描、键盘焦点检查、屏幕阅读器树检查、文本间距检查，并可生成标注截图与 JSON 报告。通过 npm 全局安装或 Docker 镜像运行，支持 stdio 与 HTTP 传输，另有交互式 REPL 模式供终端手动调用工具。README 明确说明自动化检查不能证明 WCAG 合规，仍需人工无障碍测试。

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

- scan_page 运行 axe 检查并可输出标注全页截图
- audit_keyboard / audit_screen_reader / audit_text_spacing 等审计工具保存 JSON 报告
- 自动检查覆盖 WCAG 2.0/2.1/2.2 标准（A/AA/AAA）
- 提供 MCP 服务器、交互式 REPL、浏览器扩展三种运行模式

## 适用场景

- 让编程 agent 在开发流程中对我的本地应用做无障碍扫描
- 批量检查网页的颜色对比度、ARIA、表单与键盘导航问题
- 在容器环境中以预配置镜像运行无障碍审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L23: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:
> L156: When launched without a subcommand, the process starts an MCP server that communicates over stdio. This is the mod

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 56 --> 60
    line [59, 57, 59, 59]
```

2026-10-29 59 → 2026-12-01 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `25641f81e9be` · [字段定义](../../DATASET.md)*
