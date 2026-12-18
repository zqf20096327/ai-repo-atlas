# JustasMonkev/mcp-accessibility-scanner

⭐ 59 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**供编程 agent 调用的网页无障碍审计 MCP 服务器**

基于 axe-core 的 MCP 服务器，接入 Claude Desktop、VS Code、Claude Code 等编程 agent，提供 scan_page、audit_keyboard、audit_screen_reader、audit_text_spacing 等工具，对网页执行 WCAG 2.0/2.1/2.2 检查、键盘焦点测试与可访问性树审计，输出 JSON 报告和带标注截图。支持 stdio 与 HTTP 传输、交互式 REPL、浏览器扩展模式与移动设备模拟。README 明确自动检查不能证明 WCAG 合规，仍需人工测试；audit_screen_reader 不使用真实屏幕阅读器。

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

- 提供 axe 扫描、键盘操作、表单校验、文本间距、可访问性树审计等 MCP 工具
- scan_page 可生成带规则标注的全页截图（annotateScreenshot）
- npm/Docker/VS Code 多种安装方式，Docker 镜像内置 Chromium
- 支持交互式 REPL 终端模式与浏览器扩展连接模式

## 适用场景

- 在编程 agent 里对本地开发中的网页跑无障碍检查
- 生成带违规标注的截图和 JSON 审计报告供团队复查
- 用 REPL 手动逐页测试键盘导航与屏幕阅读器树

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings for
> L23: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-11-19 59 → 2026-12-18 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2502e0257f2e` · [字段定义](../../DATASET.md)*
