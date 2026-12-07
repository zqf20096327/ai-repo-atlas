# bimwright/dwg-mcp

⭐ 42 · C# · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/bimwright/dwg-mcp) · [官网](https://bimwright.dev) · 个人维护

**连接 AI 客户端与本地 AutoCAD 的 MCP 网关，操作 DWG 图纸**

dwg-mcp 是一个本地 MCP 网关，通过 ObjectARX .NET API 将支持 MCP 的 AI 客户端接入本机运行的 Autodesk AutoCAD 2022-2027 会话，提供 78 个类型化工具（10 个工具集，默认启用 54 个），覆盖实体与图层查询、DWG 几何绘制与编辑、块与标注操作、视图截图、DXF 导出、文本 Unicode 处理及 Roslyn C# 脚本执行。安全机制包括 --read-only 模式、PID/文档确认、令牌认证的本地回环传输，且始终阻止运行 LISP。以 Apache-2.0 许可发布，仅支持 Windows。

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

- 78 个 MCP 工具覆盖查询、绘制、修改、标注、导出等 10 个工具集
- 本地回环传输（Loopback TCP / Named Pipe），无需云端中转
- --read-only 模式、PID/文档确认、阻止 LISP 执行等安全控制
- ToolBaker 可将重复工作流固化为可复用工具

## 适用场景

- 让 AI 客户端直接查询和分析大型 DWG 图纸
- 通过自然语言指令绘制和修改 AutoCAD 图形
- 批量插入块、添加尺寸标注并导出 DXF
- 用 C# 脚本扩展自定义 CAD 自动化工具

## 场景标签

 · 领域:工程/建筑设计与 CAD 自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk AutoCAD 2022-2027.
> L17: `dwg-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L26: |MCP protocol|MCP stdio (Tools, Prompts, explicit permission annotations, response budgets)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 12 --> 44
    line [14, 27, 29, 31, 33, 32, 33, 35, 38, 39, 40, 41, 40, 41, 42]
```

2026-11-07 14 → 2026-12-07 42（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f76ab08e2e85` · [字段定义](../../DATASET.md)*
