# JustasMonkev/mcp-accessibility-scanner

⭐ 61 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**面向编码 Agent 的 MCP 无障碍审计服务器：axe 扫描与键盘焦点检查**

基于 axe-core 的 MCP 服务器，让接入的编码 Agent 完成网页无障碍审计：scan_page 运行 WCAG 2.0/2.1/2.2 自动检查并可生成标注截图，audit_keyboard 检查键盘焦点操作，audit_screen_reader 检查浏览器无障碍树与可访问名称，audit_text_spacing 检查文本间距，结果保存为 JSON 报告并附修复指引。默认以 stdio MCP 服务器运行，也提供终端交互 REPL 模式。README 明确说明自动检查不能证明 WCAG 合规，仍需人工测试；audit_screen_reader 并非使用真实读屏软件。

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

- scan_page 支持 annotateScreenshot 生成标注 PNG 截图
- 覆盖 WCAG 2.0/2.1/2.2 A/AA/AAA 级自动检查
- 提供 MCP stdio、HTTP（Compose）、交互 REPL 三种运行模式
- Docker 镜像内置 Chromium，无需额外浏览器配置

## 适用场景

- 让编码 Agent 在开发流程中对本地页面跑无障碍扫描
- 检查表单校验、键盘导航与文本间距问题
- 批量扫描多页面状态并留存 JSON 审计报告

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Accessibility checks inside your coding agent: axe scans, keyboard-focus checks and repeatable reports.
> L11: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings fo

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-12-04 59 → 2027-01-02 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9772e891d476` · [字段定义](../../DATASET.md)*
