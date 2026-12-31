# JustasMonkev/mcp-accessibility-scanner

⭐ 61 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码代理运行 axe 无障碍审计的 MCP 服务器**

基于 axe-core 的 MCP 服务器，供 Claude Desktop、Claude Code、VS Code 等客户端中的编码代理调用：提供 scan_page（含自动标注截图）、键盘焦点审计、无障碍树检查、文本间距检查等工具，输出 JSON 审计报告与修复建议链接，并支持浏览器自动化操作（点击、输入、截图、保存 PDF）。安装方式包括 npm 全局安装、Docker 镜像、VS Code CLI 与 Bun 运行；自带交互式 REPL 终端模式。README 明确说明自动检查不能证明 WCAG 合规，仍需人工测试。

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

- scan_page 可生成带违规标注的全页 PNG 截图
- 覆盖 WCAG 2.0/2.1/2.2 各级别自动检查并保存 JSON 报告
- 支持 stdio MCP 模式与交互式 REPL 两种运行方式
- Docker 镜像预装 Chromium，无需额外浏览器配置

## 适用场景

- 让编码代理在开发流程中对页面跑 axe 无障碍检查
- 对多标签/多页面工作流做键盘导航审计
- 保存可复现的审计报告供后续复查

## 场景标签

`浏览器自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L11: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings fo
> L13: ## Quickstart: connect your coding agent
> L27: Add this stdio server to your coding agent's MCP configuration, then restart or reconnect the client:

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-12-02 59 → 2026-12-31 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `509ac9bc487c` · [字段定义](../../DATASET.md)*
