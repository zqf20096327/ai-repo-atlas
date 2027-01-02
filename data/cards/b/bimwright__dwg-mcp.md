# bimwright/dwg-mcp

⭐ 70 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bimwright/dwg-mcp) · [官网](https://bimwright.dev/dwg-mcp) · 组织维护 · 中文 README

**将 MCP 客户端接入本地 AutoCAD 的网关：查询/绘制/编辑 DWG**

面向使用 MCP 客户端（Claude、Codex、OpenCode 等）的工程与 CAD 用户，通过 ObjectARX .NET API 在本地连接 AutoCAD 2022-2027 会话，无需云端中转。提供 84 个类型化工具（10 组工具集，默认 60 个），覆盖实体/图层/块查询、几何绘制与修改、标注与尺寸、视图截图、DXF 导出、Roslyn C# 脚本与 ToolBaker 工具烘焙。安全机制包括 --read-only 模式、PID/文档确认、令牌认证的本地回环/命名管道传输，且永久阻止 LISP 执行。安装提供 Windows Setup 包、PowerShell ZIP 或源码构建，宿主要求 Windows 版 AutoCAD 2022-2027。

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

- 84 个 MCP 工具覆盖查询、绘制、修改、标注、视图、导出与 C# 脚本
- 本地回环 TCP（2022-2024）/命名管道（2025-2027）传输，32 字节会话令牌认证
- --read-only 模式（31 个只读工具）、PID/文档确认、原子批处理、LISP 永久阻止
- ToolBaker 将重复工作流烘焙为可复用工具

## 适用场景

- 让 AI 客户端读取并分析大型 DWG 图纸的图层与实体分布
- 通过对话指令在 AutoCAD 中绘制、修改几何并添加标注尺寸
- 捕获视口图像做视觉检查并导出 DXF
- 用受控 C# 脚本或烘焙工具固化重复 CAD 工作流

## 场景标签

 · 领域:AEC/CAD 工具

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk AutoCAD 2022-2027.
> L18: `dwg-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year AutoCAD plugin|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 73
    line [40, 41, 42, 43, 47, 48, 50, 52, 55, 56, 58, 59, 61, 63, 65, 66, 70, 70]
```

2026-12-04 40 → 2027-01-02 70（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cb823323092b` · [字段定义](../../DATASET.md)*
