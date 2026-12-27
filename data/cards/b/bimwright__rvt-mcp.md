# bimwright/rvt-mcp

⭐ 234 · C# · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/bimwright/rvt-mcp) · [官网](https://bimwright.dev/rvt-mcp) · 组织维护

**供 MCP AI 客户端操作本地 Autodesk Revit 的 .NET 网关**

本地运行的 Model Context Protocol 网关，通过 .NET 10 stdio 服务器与按年份编译的 Revit 进程内插件，把支持 MCP 的 AI 客户端（Claude、Codex、OpenCode 等）接入本地 Autodesk Revit 2022-2027 会话。提供 24 个工具集共 266 个类型化工具（裸启动 68 个），覆盖 BIM 元素查询与编辑、视图/图纸、明细表、MEP 与结构建模、几何碰撞检查、多格式导出及本地 Roslyn C# 脚本执行。传输为本机回环 TCP/命名管道并带 token 认证，无云端中继；含 --read-only、PID/文档固定、警告回滚等安全控制。要求 Windows 与完整版 Revit（Viewer 不支持），Apache-2.0 许可。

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

- 24 个工具集共 266 个类型化 MCP 工具，覆盖查询、建模、明细表、导出、C# 脚本
- 本地回环 TCP/命名管道传输，token 认证，无云端中继
- 安全控制：--read-only（107 个只读工具）、PID/文档固定、警告回滚、原子批处理
- 支持 Revit 2022-2027 六个年度版本与 15 种界面语言

## 适用场景

- 用 AI 客户端检查模型、批量修改元素类型并读取回结果
- 让 agent 给门窗图元添加标注并生成可点击定位的报告
- 读取明细表字段与行、标记重复编号并导出 CSV
- 通过 revit_send_code_to_revit 在 Revit 内运行受控 C# 脚本

## 场景标签

 · 领域:AEC/BIM 工具

## 证据(README 行号)

> L5:  Local Model Context Protocol (MCP) gateway for Autodesk Revit 2022-2027.
> L23: |Architecture|.NET 10 MCP stdio server + in-process per-year Revit add-in|
> L25: |Tool surface|266 typed tools across 24 toolsets (68 bare default)|

## 星数曲线

```mermaid
xychart-beta
    title "bimwright/rvt-mcp 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 153 --> 241
    line [160, 161, 169, 170, 177, 181, 184, 186, 190, 193, 195, 202, 203, 205, 206, 207, 212, 214, 216, 217, 219, 224, 225, 231, 232, 234]
```

2026-11-28 160 → 2026-12-27 234（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a858d49b96d0` · [字段定义](../../DATASET.md)*
