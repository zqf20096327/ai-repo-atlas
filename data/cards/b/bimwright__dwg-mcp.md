# bimwright/dwg-mcp

⭐ 52 · C# · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/bimwright/dwg-mcp) · [官网](https://bimwright.dev/dwg-mcp) · 组织维护 · 中文 README

**把 MCP AI 客户端接入本地 AutoCAD 的网关，操控 DWG 图纸**

通过 AutoCAD 原生 ObjectARX .NET API 将 MCP 客户端连接到本地 AutoCAD 2022-2027 会话，本地 stdio 传输、无云端中转。提供 84 个类型化工具（10 个工具集，裸启动 60 个），覆盖查询审计、绘图修改、块/标注/尺寸、视图截取、DXF 导出、C# 脚本与 ToolBaker。安全机制包括 --read-only 模式（31 个只读工具）、PID/文档确认、原子批处理，并始终阻断 LISP 执行。安装方式为 PowerShell Setup ZIP 或源码构建，依赖 Windows 版 AutoCAD。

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

- 84 个类型化 MCP 工具，分 10 个工具集（裸启动 60 个）
- --read-only 模式与 32 字节会话令牌认证的本地回环传输
- Roslyn 同步 C# 脚本与 ToolBaker 工具烘焙
- 始终阻断 dwg_run_lisp，提供 .lsp 检查替代路径

## 适用场景

- 让 AI 客户端审计大型 DWG 文件并分层报告
- 通过自然语言指令在 AutoCAD 中绘图和修改实体
- 捕获图纸视图图像并导出 DXF
- 将重复性 CAD 工作流固化为可复用工具

## 场景标签

 · 领域:CAD/BIM 工具

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk AutoCAD 2022-2027.
> L18: `dwg-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L27: |MCP protocol|MCP stdio (Tools, Prompts, explicit permission annotations, response budgets)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 54
    line [33, 32, 33, 35, 38, 39, 40, 41, 40, 41, 42, 43, 47, 48, 50, 52, 52]
```

2026-11-20 33 → 2026-12-19 52（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `84513ab67951` · [字段定义](../../DATASET.md)*
