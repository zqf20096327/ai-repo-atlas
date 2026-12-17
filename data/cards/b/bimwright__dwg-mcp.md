# bimwright/dwg-mcp

⭐ 50 · C# · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/bimwright/dwg-mcp) · [官网](https://bimwright.dev/dwg-mcp) · 组织维护 · 中文 README

**MCP 网关：让 AI 客户端操作本地 AutoCAD 绘制与编辑 DWG**

面向 MCP 客户端的本地网关，通过 AutoCAD 原生 ObjectARX .NET API 连接本地 AutoCAD 2022-2027 会话，无云端中转。提供 78 个类型化工具（10 个工具集，默认启用 54 个），覆盖实体/图层/块查询、几何绘制与修改、标注与尺寸、视口截图、DXF 导出及 Roslyn C# 脚本执行。安全机制包括 --read-only 模式、PID/文档确认、原子批处理，并永久阻止 LISP 执行。Windows 平台，Apache-2.0 许可。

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

- 78 个 MCP 工具跨 10 个工具集（54 个默认启用，29 个只读）
- 通过 ObjectARX .NET API 直连本地 AutoCAD，无云端中转
- --read-only 模式与 PID/文档确认、原子批处理等安全控制
- Roslyn C# 同步脚本与 ToolBaker 可将重复工作流固化为工具

## 适用场景

- 用 Claude 等 AI 客户端查询和审计大型 DWG 文件
- 通过自然语言指令绘制和修改 CAD 几何
- 从绘图中截取视口图像供 AI 检查
- 让 AI 批量改写文本标注并导出 DXF

## 场景标签

 · 领域:CAD/AEC 自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk AutoCAD 2022-2027.
> L18: `dwg-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 31 --> 51
    line [33, 32, 33, 35, 38, 39, 40, 41, 40, 41, 42, 43, 47, 48, 50, 50]
```

2026-11-18 33 → 2026-12-17 50（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eaa3577da382` · [字段定义](../../DATASET.md)*
