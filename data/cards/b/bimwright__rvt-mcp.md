# bimwright/rvt-mcp

⭐ 190 · C# · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev) · 个人维护 · 中文 README

**将 MCP AI 客户端接入本地 Revit 的网关：查询与编辑 BIM**

本地运行的 .NET MCP stdio 网关，通过每版本 Revit 插件把 Claude 等 stdio MCP 客户端连接到本机 Autodesk Revit 2022-2027 会话，不经过云端中转。提供 24 个工具集共 257 个类型化工具，覆盖 BIM 元素查询、几何建模与编辑、视图/图纸/标注、明细表与参数、导出（PDF/IFC 等）以及本地 Roslyn C# 脚本执行。安全机制包括 --read-only 模式（105 个只读工具）、PID/文档锁定、警告回滚与原子批处理。支持 Windows 桌面版 Revit，不支持 Revit Viewer。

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

- 257 个 MCP 工具、24 个工具集，覆盖查询/建模/图纸/导出/脚本
- 本地传输（Loopback TCP / Named Pipe）带 token 认证，无云端中转
- --read-only 模式（105 只读工具）、PID 锁定、警告自动回滚
- revit_send_code_to_revit 在 Revit 内运行 Roslyn C#，可用 --disable-send-code 关闭

## 适用场景

- 让 AI 客户端检查视图中缺失 Mark 值的门并生成可点击报告
- 通过自然语言批量修改构件类型并回读结果
- 读取明细表数据、标记重复编号并导出 CSV
- 以 dry-run 模式预览图纸视口对齐后再执行

## 场景标签

 · 领域:AEC/BIM 工具链

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 113 --> 197
    line [120, 124, 125, 126, 129, 131, 133, 135, 136, 139, 140, 141, 143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 190]
```

2026-11-08 120 → 2026-12-08 190（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f803ef46650f` · [字段定义](../../DATASET.md)*
