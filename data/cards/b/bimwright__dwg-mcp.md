# bimwright/dwg-mcp

⭐ 41 · C# · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/bimwright/dwg-mcp) · 个人维护

**AutoCAD 2022-2027 的 MCP 网关：让 AI agent 读取、翻译并改写 DWG 图纸文本**

由两部分组成的本地 MCP 网关：.NET 10 MCP server（由 Claude Code、Cursor 等 stdio 客户端启动）与运行在 AutoCAD 内的版本专用 .NET 插件，二者经 TCP NDJSON（2022-2024）或命名管道（2025-2027）通信，最终调用 AutoCAD .NET API。核心能力包括选中文字的空间聚类成句、Unicode 字体样式自动创建与套用、高度补偿、MText 转换、单次撤销事务，以及 C# 代码执行工具。数据全程留在本机。提供 Setup ZIP 安装器、NuGet 网关包、Claude Desktop mcpb 与源码构建四种途径。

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

- 空间聚类将碎片化文字按块/行/列/段落组合成逻辑句
- 自动创建 Unicode 文本样式解决 SHX 字体无法显示越南文/中日韩的问题
- 单次事务封装操作，支持 --read-only 模式与按 PID 绑定目标实例
- 提供 78 个工具，README 附 19 天生产图纸使用的调用统计

## 适用场景

- 将外文工程图纸中选中的文字批量翻译并就地改写
- 让 AI agent 通过 MCP 读取和操作 AutoCAD 图形数据库
- 在 Claude Desktop/Cursor 中接入本地 DWG 工作流

## 场景标签

 · 领域:CAD/AEC 工具

## 证据(README 行号)

> L22: `dwg-mcp` is a local MCP gateway for Autodesk AutoCAD 2022-2027 DWG workflows.
> L26: - **Bimwright.Dwg.Server**: a .NET 10 MCP server launched by Claude Code, Cursor, OpenCode, or another stdio MCP cl
> L29: The agent talks MCP. The server talks to the plugin over a local wire: TCP NDJSON for AutoCAD 2022–2024, and a Name

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/dwg-mcp 星数(近 17 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 12 --> 43
    line [20, 22, 23, 24, 14, 27, 29, 31, 33, 32, 33, 35, 38, 39, 40, 41, 41]
```

2026-10-29 20 → 2026-12-01 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3a58b825ed07` · [字段定义](../../DATASET.md)*
