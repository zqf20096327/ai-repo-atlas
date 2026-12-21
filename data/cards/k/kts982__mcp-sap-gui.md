# kts982/mcp-sap-gui

⭐ 70 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kts982/mcp-sap-gui) · [官网](https://pypi.org/project/mcp-sap-gui/) · 个人维护

**让 AI 助手通过 MCP 操作 SAP GUI 的服务器**

一个 MCP server，通过 SAP 官方 Scripting API 让 MCP 客户端中的 AI 助手读取 SAP GUI for Windows 的屏幕、ALV 表格与树控件，填写字段、运行事务、处理弹窗，并在保存前展示屏幕与待写入值的预览等待用户批准。安全机制包括事务策略、按 SAP 系统的规则文件、审计日志，以及以登录 SAP 用户的权限运行。要求 Windows、SAP GUI 8.00/8.10 且启用 Scripting，通过 uv 从 PyPI 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 SAP 官方 Scripting API 读写屏幕、表格、字段并运行事务
- 保存前展示屏幕与值的预览，需用户确认（部分客户端不支持确认弹窗则拒绝保存）
- 事务策略、按系统规则、审计日志与以登录用户权限执行的安全机制
- 支持任意可启动本地 MCP server 的客户端

## 适用场景

- 用自然语言在 SAP 中查询事务和长表格数据
- 让 AI 助手代填 SAP 表单与维护表内容
- 以只读或受限事务策略方式让助手在试验系统中操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An MCP server that lets AI assistants work in **SAP GUI for Windows**: ask in plain language, and the assistant read
> L9: It works with any MCP client that can start a local server: Claude Code, GitHub Copilot, Codex, Google Antigravity a

## 星数曲线

```mermaid
xychart-beta
    title "kts982/mcp-sap-gui 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 54 --> 71
    line [55, 57, 59, 61, 62, 63, 66, 67, 68, 69, 70, 70]
```

2026-11-22 55 → 2026-12-21 70（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `63881d6ab425` · [字段定义](../../DATASET.md)*
