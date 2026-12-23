# bimwright/rvt-mcp

⭐ 224 · C# · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护 · 中文 README

**给 Revit 用户的本地 MCP 网关：让 AI 客户端查询与编辑 BIM 模型**

通过 .NET 10 MCP stdio 服务与按年度编译的 Revit 进程内插件，将支持 MCP 的 AI 客户端（Claude、Codex、OpenCode 等）连接到本地 Autodesk Revit 2022-2027 会话，走回环 TCP/命名管道本地传输，不经过云端中转。提供 24 个工具集、266 个类型化工具，覆盖 BIM 元素查询与建模、视图/图纸/注释、明细表与工程量、MEP 与结构构件、PDF/IFC/DWG 等格式导出、Roslyn C# 本地脚本执行。带 --read-only 模式（107 个只读工具）、PID/文档锁定、警告回滚等安全控制。仅支持 Windows 桌面完整版 Revit，不支持 Revit Viewer。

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

- 266 个类型化工具覆盖 24 个工具集，裸启动注册 68 个（39 个只读）
- --read-only 模式在注册时剥离全部写入、导出与代码执行工具
- 本地回环传输 + 每会话随机令牌认证，写入前需确认 PID 与活动文档
- revit_send_code_to_revit 在 Revit 内运行完整信任的 Roslyn C#，可禁用

## 适用场景

- 让 AI 客户端检查模型中缺少标记的门窗并生成可点击报告
- 自然语言驱动批量修改构件类型并回读结果
- 通过 AI 对话导出明细表为 CSV 或图纸为 PDF/IFC
- 用只读模式安全审计模型警告与视图命名规范

## 场景标签

 · 领域:建筑/工程/施工（AEC）/BIM 自动化

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L18: `rvt-mcp` connects MCP-capable AI clients (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Herme
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 135 --> 232
    line [143, 149, 153, 157, 160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212, 214, 216, 217, 219, 224]
```

2026-11-24 143 → 2026-12-23 224（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `00e4c214cd29` · [字段定义](../../DATASET.md)*
