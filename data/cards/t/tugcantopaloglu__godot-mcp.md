# tugcantopaloglu/godot-mcp

⭐ 554 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tugcantopaloglu/godot-mcp) · 个人维护

**给 AI 助手全权控制 Godot 4.x 引擎的 MCP 服务器**

一个 Model Context Protocol 服务器，为 AI 助手提供对 Godot 4.x 引擎的 162 个工具，覆盖场景读写、运行时代码执行、节点属性/信号操作、动画、物理、音频、网络、3D/2D 渲染与项目创建等。在原版 20 工具的 godot-mcp 基础上扩展而来，支持 GDScript 与 C#/.NET 项目脚手架和脚本生成，提供 GDScript 无头诊断校验、GUT/gdUnit4 测试运行、调试输出分页读取，以及 compact 工具模式以减少客户端上下文占用。要求 Godot 4.4+，经 Godot 4.7 测试。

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

- 162 个工具覆盖 Godot 引擎网络、渲染、UI、音频、动画、物理、场景与项目管理
- 运行时执行任意 GDScript（game_eval，支持 await 与暂停状态下运行）
- 无头 GDScript 语法/类型校验与 GUT、gdUnit4 测试套件运行
- compact 工具模式将上下文占用从约 20,000 tokens 降至约 150 tokens

## 适用场景

- 让 AI 助手在会话中直接创建和修改 Godot 场景、项目设置与脚本
- AI 驱动的游戏调试：读取运行中游戏的错误、日志与性能数据
- 为 Godot .NET/C# 项目生成脚本并批量校验语法类型错误
- 无头批量修改 .tscn 场景文件与 .tres 资源，适合 CI/CD 导出

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A comprehensive Model Context Protocol (MCP) server that gives AI assistants **full control** over the Godot game en
> L13: The original godot-mcp provided 20 tools for basic project management and scene creation. This fork extends it to *
> L42: - **.NET / C# support** - Scaffold C# projects and generate C# scripts (`create_project` with `dotnet: true`, `crea

## 星数曲线

```mermaid
xychart-beta
    title "tugcantopaloglu/godot-mcp 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 492 --> 559
    line [497, 510, 512, 513, 512, 515, 518, 519, 520, 521, 522, 525, 528, 530, 542, 547, 549, 551, 552, 553, 554]
```

2026-11-07 497 → 2026-12-07 554（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0645a1abf137` · [字段定义](../../DATASET.md)*
