# bimwright/rvt-mcp

⭐ 217 · C# · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护 · 中文 README

**把 AI 客户端接入本地 Revit 的 MCP 网关，操作 BIM 模型**

面向 Revit 2022-2027 的本地 MCP 网关：通过 .NET stdio 服务器与按年份编译的 Revit 进程内插件，将支持 MCP 的 AI 客户端（Claude、Codex、OpenCode 等）连到本地 Revit 会话，提供 265 个类型化工具，覆盖查询/建模、视图与图纸、明细表、MEP 与结构、导出、Roslyn C# 脚本执行；传输走回环 TCP/命名管道并带 token 认证，支持 --read-only、PID/document 钉定、警告回滚等安全控制。要求本机安装 Windows 桌面版 Revit（Viewer 不支持），提供 Windows 安装包、PowerShell ZIP 或源码构建三种安装方式。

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

- 265 个 MCP 工具分 24 个工具集，含查询、建模、图纸、明细表、导出等
- 本地回环传输 + token 认证，无云中转；--read-only 提供 106 个只读工具
- revit_send_code_to_revit 运行 Roslyn C# 脚本，支持自定义 baked tools
- 支持 Revit 2022-2027 六个版本，安装包预置各年份插件

## 适用场景

- 让 AI 客户端查询和审计 Revit 模型中的构件与参数
- 通过对话批量修改构件类型、标注门窗并生成报告
- 驱动 Revit 导出 PDF/DWG/IFC 等多种格式
- 在只读模式下让 agent 做模型健康检查与命名规范分析

## 场景标签

 · 领域:AEC/BIM 工具集成

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 134 --> 224
    line [141, 143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212, 214, 216, 217]
```

2026-11-22 141 → 2026-12-21 217（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e9c86dd2716` · [字段定义](../../DATASET.md)*
