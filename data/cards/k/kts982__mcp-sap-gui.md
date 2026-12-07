# kts982/mcp-sap-gui

⭐ 66 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kts982/mcp-sap-gui) · [官网](https://pypi.org/project/mcp-sap-gui/) · 个人维护

**让 AI 助手通过 MCP 操作 SAP GUI 的服务器**

一个 MCP 服务器，通过 SAP 自带的 Scripting API 让 AI 助手读取 SAP GUI for Windows 的屏幕、ALV 表格与经典报表，填写字段、运行事务码并处理弹窗，保存操作前先弹出预览并等待用户确认。安全机制包括事务策略/只读模式、审计日志，并以上登录 SAP 用户的权限运行。需要 Windows、SAP GUI（8.00/8.10）及启用的 Scripting，经 PyPI 通过 uv 安装，支持 Claude Code、GitHub Copilot、Codex 等 MCP 客户端。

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

- 读取屏幕/ALV 表格/树控件，填写字段与表单，运行事务码
- 保存前显示屏幕与写入值预览，需用户确认
- 事务策略与只读模式限制可执行范围，审计日志记录每次调用
- 识别多种语言的弹窗、警告与 SAP 消息

## 适用场景

- 用自然语言让 AI 助手查询 SAP 事务和报表数据
- 批量填写 SAP 表单字段并由人工确认保存
- 为 SAP Basis/安全团队提供带审计日志的受控自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An MCP server that lets AI assistants work in **SAP GUI for Windows**: ask in plain language, and the assistant read
> L9: It works with any MCP client that can start a local server: Claude Code, GitHub Copilot, Codex, Google Antigravity a
> L27: - uv, which runs the server from PyPI.

## 星数曲线

```mermaid
xychart-beta
    title "kts982/mcp-sap-gui 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 40 --> 68
    line [42, 47, 48, 49, 50, 51, 53, 55, 57, 59, 61, 62, 63, 66, 66]
```

2026-11-02 42 → 2026-12-07 66（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `415bbb1534ae` · [字段定义](../../DATASET.md)*
