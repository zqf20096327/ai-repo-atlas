# bimwright/rvt-mcp

⭐ 212 · C# · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护 · 中文 README

**面向 AI 客户端的 Revit 本地 MCP 网关，查询与编辑 BIM 模型**

本地运行的 .NET MCP stdio 网关加 Revit 进程内插件，把支持 MCP 的 AI 客户端接入本机 Autodesk Revit 2022-2027 会话。提供 263 个类型化工具（24 个工具集，默认注册 66 个），覆盖 BIM 元素查询、几何建模与编辑、视图/图纸/注释、明细表与工程量、MEP 与结构构件、多格式导出，以及 Roslyn C# 脚本执行。带只读模式、PID/文档确认、警告回滚等安全控制，通信经令牌认证的本地回环，不经云端中转。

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

- 263 个类型化工具覆盖 24 个工具集，含查询/建模/导出/C# 脚本
- 本地回环传输（TCP/命名管道）带会话令牌认证，无云端中转
- --read-only 提供 106 个只读工具，写入前需 PID 与文档确认，警告默认回滚
- 支持 2022-2027 六个 Revit 版本，安装包内置预编译插件

## 适用场景

- 让 Claude 等 AI 客户端直接查询和编辑本地 Revit 模型
- 用自然语言批量标记构件、生成报告并导出图纸/明细表
- 通过 AI 执行碰撞检测、模型审计等 BIM 工作流
- 在 Revit 内运行 C# 脚本完成自定义自动化操作

## 场景标签

 · 领域:AEC/BIM 工具

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 129 --> 214
    line [136, 139, 140, 141, 143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 207]
```

2026-11-18 136 → 2026-12-17 207（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `68b1e1d4c69a` · [字段定义](../../DATASET.md)*
