# JustasMonkev/mcp-accessibility-scanner

⭐ 61 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/JustasMonkev/mcp-accessibility-scanner) · [官网](https://www.npmjs.com/package/mcp-accessibility-scanner) · 个人维护

**让编码 Agent 对网页执行 axe 无障碍审计的 MCP 服务器**

一个 Model Context Protocol 服务器，通过 stdio 或 HTTP 接入 Claude Desktop、Claude Code、VS Code 等客户端，提供 scan_page、audit_keyboard、audit_screen_reader、audit_text_spacing 等工具：运行 axe-core 检查 WCAG 2.0/2.1/2.2 判据、键盘焦点、无障碍树与文本间距，保存 JSON 报告与标注截图。README 声明自动检查不能认证 WCAG 合规，audit_screen_reader 不使用真实读屏软件，仍需人工测试。支持 npm 全局安装、Docker 镜像与交互式 REPL 模式。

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

- scan_page 可输出带标注的全页 PNG 与 JSON 节点详情
- 覆盖 WCAG 2.0/2.1/2.2 A/AA/AAA 级自动检查
- 支持键盘焦点、表单校验、读屏树与文本间距审计
- 提供 stdio MCP 服务器、交互 REPL 与浏览器扩展三种运行方式

## 适用场景

- 在编码 Agent 工作流中对本地页面跑无障碍扫描
- 批量检查颜色对比、ARIA、表单、键盘导航等违规类别
- 生成 JSON 审计报告与标注截图供团队复查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: This MCP server lets your coding agent inspect a page, run axe checks, exercise keyboard focus and save findings fo
> L194: When launched without a subcommand, the process starts an MCP server that communicates over stdio. This is the mod

## 星数曲线

```mermaid
xychart-beta
    title "JustasMonkev/mcp-accessibility-scanner 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-11-28 59 → 2026-12-27 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6020b177311e` · [字段定义](../../DATASET.md)*
