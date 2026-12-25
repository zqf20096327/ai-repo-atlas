# JustasMonkev/mcp-accessibility-scanner

⭐ 60 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码 agent 调用 axe-core 对网页执行无障碍审计的 MCP 服务器**

一个 Model Context Protocol 服务器，供编码 agent 调用对网页执行无障碍审计：基于 axe-core 扫描 WCAG 2.0/2.1/2.2 判据、检查键盘焦点、读取浏览器无障碍树，并生成 JSON 报告与标注截图。通过 npm、Docker、VS Code CLI 或 Bun 安装，以 stdio 或 HTTP 方式接入 MCP 客户端，另有终端交互 REPL 模式。README 声明自动化检查不能证明 WCAG 合规，且不使用真实屏幕阅读器测试。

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

- scan_page 等工具基于 axe-core 执行自动化 WCAG 检查并输出修复建议链接
- 支持标注截图（annotateScreenshot）与 JSON 审计报告保存
- 提供浏览器自动化：点击、键盘输入、截图、PDF、多标签页管理
- 支持 npm、Docker、VS Code CLI 与 Bun 多种安装运行方式

## 适用场景

- 在编码 agent 里对本地产的网页应用做自动化无障碍扫描
- 对表单、键盘导航、颜色对比等违规类别做专项检查并留存报告
- 配合浏览器扩展模式审计已登录的真实浏览器会话

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # MCP Accessibility Scanner 🔍
> L11: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings fo
> L27: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-26 59 → 2026-12-25 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0cd239810ba4` · [字段定义](../../DATASET.md)*
