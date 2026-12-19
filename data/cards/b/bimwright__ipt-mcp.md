# bimwright/ipt-mcp

⭐ 32 · C# · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/bimwright/ipt-mcp) · [官网](https://bimwright.dev/ipt-mcp) · 个人维护 · 中文 README

**连接 MCP AI 客户端与本地 Autodesk Inventor 的 .NET 网关**

本地 MCP 网关，通过 Inventor 原生 .NET API 将支持 MCP 的 AI 客户端（stdio）接入本地 Autodesk Inventor 2022-2027 会话，无需云端中转。暴露 154 个类型化工具（19 个工具集），覆盖参数化零件与草图、装配放置与校验（BOM/干涉/自由度）、原生工程图、Excel 参数联动、钣金与 iLogic，以及本地 Roslyn C# 脚本执行。提供 `--read-only`（仅 40 个只读工具）与 `--disable-send-code` 等安全开关，Windows 提供安装包或 PowerShell 脚本安装，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 154 个 MCP 工具覆盖零件、装配、工程图、钣金、iLogic 与 C# 脚本
- 本地传输（回环 TCP / 命名管道）+ 会话令牌认证，无云中转
- `--read-only` 40 工具白名单、PID 文档确认、输出预算等安全控制
- 支持 Inventor 2022-2027 多版本并行的按年份 add-in

## 适用场景

- 让 Claude 等 MCP 客户端直接操作本地 Inventor 建参数化零件和装配
- 用自然语言让 Agent 检查装配 BOM、干涉与间隙并生成原生工程图
- 通过 iLogic 与 C# 脚本工具自动化重复 CAD 工作流
- 导出 STEP/STL/DXF 供后续 CFD 或 Revit 互操作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Inventor 2022-2027.
> L18: `ipt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Inventor add-in (STA marshaled)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/ipt-mcp 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 19 --> 33
    line [20, 21, 22, 23, 24, 26, 27, 28, 29, 30, 31, 32]
```

2026-11-20 20 → 2026-12-19 32（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9f6d557026d9` · [字段定义](../../DATASET.md)*
