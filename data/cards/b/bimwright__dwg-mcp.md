# bimwright/dwg-mcp

⭐ 59 · C# · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bimwright/dwg-mcp) · [官网](https://bimwright.dev/dwg-mcp) · 组织维护 · 中文 README

**连接 MCP AI 客户端与本地 AutoCAD 的网关，读写 DWG**

面向使用 MCP 客户端操作 AutoCAD 图纸的工程师：通过 ObjectARX .NET API 连接本地 AutoCAD 2022-2027 会话，提供 84 个类型化工具（默认 60 个），覆盖实体/图层/块查询、几何绘制与修改、标注与尺寸、视图截图、DXF 导出、系统变量读写和 Roslyn C# 脚本执行。传输为本地 stdio 加环回 TCP/命名管道，带会话令牌认证；支持 --read-only 模式（31 只读工具）、PID/文档确认和原子批处理，永久阻止 LISP 执行。支持 Windows 安装包、PowerShell 脚本或源码构建安装。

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

- 84 个类型化 MCP 工具（默认 60 个）覆盖查询、绘制、标注、导出
- 本地 stdio 加环回 TCP/命名管道传输，会话令牌认证，无云中继
- --read-only 模式、PID/文档确认、原子批处理与 LISP 永久阻止
- Roslyn C# 脚本执行与 ToolBaker 工具烘焙机制

## 适用场景

- 用 AI 客户端审计大型 DWG 文件的图层与实体分布
- 通过对话让代理绘制、修改几何并添加标注尺寸
- 捕获 AutoCAD 视口图像用于图纸目视检查
- 把重复工作流烘焙为可复用工具

## 场景标签

 · 领域:CAD/AEC 工具

## 证据(README 行号)

> L18: `dwg-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L5:  Local Model Context Protocol (MCP) gateway for Autodesk AutoCAD 2022-2027.

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 33 --> 61
    line [35, 38, 39, 40, 41, 40, 41, 42, 43, 47, 48, 50, 52, 55, 56, 58, 59, 59]
```

2026-11-25 35 → 2026-12-24 59（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1a201846554` · [字段定义](../../DATASET.md)*
