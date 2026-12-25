# kts982/mcp-sap-gui

⭐ 70 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kts982/mcp-sap-gui) · [官网](https://pypi.org/project/mcp-sap-gui/) · 个人维护

**让 AI 助手通过 MCP 操作 SAP GUI 的服务器**

一个 MCP 服务器，使 AI 助手能在 SAP GUI for Windows 中以自然语言工作：通过 SAP 官方 Scripting API 读取屏幕、ALV 表格与长列表，填写字段与表单，运行事务码，处理多语言弹窗。安全机制包括保存前预览并等待用户确认、事务策略限制、按 SAP 系统规则约束、审计日志，以及以登录用户权限运行。要求 Windows、SAP GUI 8.00+、uv 从 PyPI 运行，支持 Claude Code、GitHub Copilot 等任意可启动本地服务器的 MCP 客户端。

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

- 通过 SAP 官方 Scripting API 读取屏幕/表格、填写字段、运行事务与处理弹窗
- 保存操作前显示屏幕与写入值预览，等待用户批准
- 事务策略、按系统规则、审计日志等多层安全控制
- 支持任意可启动本地服务器的 MCP 客户端

## 适用场景

- 用自然语言查询 SAP 事务与长表格数据
- 让 AI 助手代为填写 SAP 表单并人工确认保存
- 以只读模式或受控事务策略辅助 SAP 日常操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: An MCP server that lets AI assistants work in **SAP GUI for Windows**: ask in plain language, and the assistant read
> L9: It works with any MCP client that can start a local server: Claude Code, GitHub Copilot, Codex, Google Antigravity a
> L27: - uv, which runs the server from PyPI.

## 星数曲线

```mermaid
xychart-beta
    title "kts982/mcp-sap-gui 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-25"]
    y-axis "stars" 58 --> 71
    line [59, 61, 62, 63, 66, 67, 68, 69, 70, 70]
```

2026-11-26 59 → 2026-12-25 70（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `29a0b5a7c0d5` · [字段定义](../../DATASET.md)*
