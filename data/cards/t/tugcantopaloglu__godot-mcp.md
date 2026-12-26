# tugcantopaloglu/godot-mcp

⭐ 572 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/tugcantopaloglu/godot-mcp) · 个人维护

**给 AI 助手全面控制 Godot 4.x 引擎的 MCP 服务器**

基于 MCP TypeScript SDK 的服务器，让 AI 助手控制 Godot 游戏引擎：170 个工具覆盖网络、3D/2D 渲染、UI、音频、动画树、场景操作、信号管理、物理、项目创建与运行时代码执行等。支持 GDScript 与 C#/.NET 项目（.NET SDK 构建、C# 脚本生成）、脚本校验、无头场景批量编辑、GitHub Actions 导出工作流生成。需 Node.js 20 以上，要求 Godot 4.4 以上，已测至 Godot 4.7/4.8。为 fork 自原 20 工具的 godot-mcp 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 170 个 MCP 工具覆盖引擎控制：场景、运行时节点操作、信号、动画、调试
- 支持 GDScript 与 C#/.NET 双技术栈（dotnet_build、C# 脚本生成）
- compact 工具模式将约 20,000 token 的工具定义压缩到约 150 token
- 无头场景批量编辑与 headless 测试运行（GUT/gdUnit4）

## 适用场景

- 让 Claude Code、Cursor 等 AI 客户端直接操作 Godot 项目
- AI 辅助编写并校验 GDScript/C# 脚本、批量修改场景
- 运行中游戏的实时调试：读属性、查性能、捕获错误日志
- 生成 GitHub Actions 导出工作流并管理 CI 流水线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A comprehensive Model Context Protocol (MCP) server that gives AI assistants **full control** over the Godot game en
> L32: - Built on the MCP TypeScript SDK v2, which needs Node.js 20 or later. A missing resource now answers with error co
> L63: - **.NET / C# support** - Scaffold C# projects and generate C# scripts (`create_project` with `dotnet: true`, `crea

## 星数曲线

```mermaid
xychart-beta
    title "tugcantopaloglu/godot-mcp 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 524 --> 576
    line [528, 530, 542, 547, 549, 551, 552, 553, 554, 555, 557, 556, 557, 560, 561, 564, 565, 568, 569, 570, 571, 570, 572, 572]
```

2026-11-27 528 → 2026-12-26 572（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `571910cce194` · [字段定义](../../DATASET.md)*
