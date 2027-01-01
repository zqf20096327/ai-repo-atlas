# bimwright/rvt-mcp

⭐ 254 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护 · 中文 README

**将 MCP 客户端接入本地 Autodesk Revit 的 .NET 网关，操作 BIM 模型**

本地运行的 Model Context Protocol 网关，通过 .NET API 将支持 MCP 的 AI 客户端连接到本机的 Autodesk Revit 2022-2027 会话，提供 266 个类型化工具（24 个工具集），覆盖 BIM 元素查询与编辑、视图与图纸管理、明细表与参数、MEP/结构构件、几何检测、多格式导出及本地 Roslyn C# 脚本执行。传输为本地回环 TCP 或命名管道，带令牌认证；提供 `--read-only`、PID/文档确认、警告回滚等安全控制。需 Windows 桌面版 Revit，不支持 Revit Viewer，许可证 Apache-2.0。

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

- 266 个 MCP 工具、24 个工具集，覆盖查询/建模/图纸/导出/C# 脚本
- 本地回环传输与令牌认证，`--read-only` 模式下 107 个只读工具
- 写入需 PID 与活动文档确认，未批准的警告默认回滚
- 支持 Revit 2022-2027 六个版本，含代理辅助安装流程

## 适用场景

- 让 AI 客户端查询与批量修改 Revit 模型元素
- 自动生成视图、图纸、标注并导出 PDF/IFC/DWG 等格式
- 用自然语言检查明细表数据并导出 CSV
- 在 Revit 内运行 AI 生成的 C# 脚本（可用开关禁用）

## 场景标签

 · 领域:建筑/工程/BIM 自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 170 --> 261
    line [177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212, 214, 216, 217, 219, 224, 225, 231, 232, 234, 235, 248, 252, 254]
```

2026-12-03 177 → 2027-01-01 254（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ac8076c1b971` · [字段定义](../../DATASET.md)*
