# bimwright/rvt-mcp

⭐ 190 · C# · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev) · 组织维护 · 中文 README

**连接 MCP AI 客户端与本地 Revit 的 .NET 网关**

通过 Revit 原生 .NET API 将 MCP stdio 客户端接入本地 Autodesk Revit 2022-2027 会话，提供 24 个工具集共 257 个类型化工具（默认 63 个裸启动），覆盖 BIM 元素查询与建模、视图/图纸/注释、明细表与参数、MEP 与结构、几何计算、多格式导出及 Roslyn C# 脚本执行。本地传输采用回环 TCP 与命名管道并按会话令牌认证，写入需 PID/文档确认，警告默认回滚，支持 --read-only（105 工具）。仅支持 Revit 桌面完整版（Viewer 不支持）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 257 个 MCP 工具覆盖查询、建模、明细表、MEP、导出等 24 个工具集
- 本地回环传输 + 会话令牌认证，写入前需 PID/文档确认，警告默认回滚
- Roslyn C# 脚本（revit_send_code_to_revit）与 ToolBaker 自定义工具
- 支持 2022-2027 六个 Revit 年度版本，各年度 add-in 自动部署

## 适用场景

- 让 Claude 等 AI 客户端直接查询与审计本地 Revit 模型
- 通过自然语言批量修改元素、排布图纸并导出 PDF/IFC/CSV
- 在只读模式下让 AI 巡检模型警告与视图命名规范
- 用 C# 脚本扩展 Revit 自动化流程

## 场景标签

 · 领域:AEC/BIM 工具链

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L17: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L26: |MCP protocol|MCP stdio (Tools, Prompts, Resources, permission hints, response budgets)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 88 --> 199
    line [97, 120, 124, 125, 126, 129, 131, 133, 135, 136, 139, 140, 141, 143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190]
```

2026-11-07 97 → 2026-12-07 190（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `03be983b7c56` · [字段定义](../../DATASET.md)*
