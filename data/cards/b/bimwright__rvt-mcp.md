# bimwright/rvt-mcp

⭐ 231 · C# · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护

**连接 AI 客户端与本地 Revit 的 MCP 网关，查询编辑 BIM**

面向 Revit 2022-2027 的本地 MCP 网关：以 .NET stdio 服务器加按年编译的 Revit 插件形式运行，通过命名管道/回环 TCP 与本地 Revit 会话通信，向支持 MCP 的 AI 客户端暴露 266 个类型化工具（24 个工具集，裸启动注册 68 个）。支持查询与审计 BIM 图元、创建与修改几何、视图/图纸/明细表管理、多格式导出，以及经 Roslyn 在 Revit 内执行 C# 脚本；提供只读模式、PID/文档锁定、警告回滚等安全控制。仅支持完整版 Revit 桌面版，需 Windows。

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

- 266 个 MCP 工具覆盖 24 个工具集，107 个为只读
- 本地回环传输 + 每会话随机 token 认证，无云中转
- 支持 Roslyn C# 脚本执行与可选的自定义 baked 工具
- 安全机制：--read-only、PID/文档确认、警告默认回滚

## 适用场景

- 让 AI 代理批量检查并修改 Revit 模型图元
- 通过对话生成并导出 PDF/DWG/IFC 等格式的图纸与数据
- 对模型做碰撞检测、变更影响评估和命名规范审查

## 场景标签

 · 领域:AEC/BIM 工具集成

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 146 --> 238
    line [153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212, 214, 216, 217, 219, 224, 225, 231]
```

2026-11-26 153 → 2026-12-25 231（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9690bf597ac8` · [字段定义](../../DATASET.md)*
