# bimwright/rvt-mcp

⭐ 212 · C# · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护 · 中文 README

**连接 AI 客户端与本地 Revit 的 MCP 网关（263 工具）**

本地运行的 Model Context Protocol 网关，通过 .NET stdio 服务与按年份编译的 Revit 插件，将支持 MCP 的 AI 客户端接入本机 Autodesk Revit 2022-2027 会话。提供 263 个类型化工具（24 个工具集），覆盖 BIM 元素查询与建模、视图/图纸/明细表管理、MEP 与结构构件、几何检测、多格式导出及 Roslyn C# 脚本执行；含 --read-only 模式、PID/文档确认、警告回滚等安全控制。仅支持 Windows 完整版 Revit，不支持 Revit Viewer。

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

- 263 个 MCP 工具跨 24 个工具集，默认注册 66 个
- 本地回环传输（TCP/Named Pipe）加 token 认证，无云端中继
- 安全控制：--read-only（106 个只读工具）、PID 确认、警告回滚、原子批处理
- 支持 Revit 2022-2027 共 6 个年份的预编译插件

## 适用场景

- 让 AI agent 查询与批量修改 BIM 元素、生成标记与报告
- 自动化视图、图纸布局与明细表导出（PDF/IFC/CSV 等）
- 通过 C# 脚本工具执行 Revit 内的自定义操作
- 模型审计：警告检查、族审计、碰撞检测与工程量统计

## 场景标签

 · 领域:建筑工程/BIM 工具

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 132 --> 219
    line [139, 140, 141, 143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212]
```

2026-11-19 139 → 2026-12-18 212（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a38c081c6313` · [字段定义](../../DATASET.md)*
