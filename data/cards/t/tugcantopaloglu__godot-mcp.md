# tugcantopaloglu/godot-mcp

⭐ 551 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/tugcantopaloglu/godot-mcp) · 个人维护

**让 AI 助手全面控制 Godot 引擎的 MCP 服务器**

一个 Model Context Protocol 服务器，向 AI 助手暴露 159 个工具，覆盖 Godot 4.x 的场景操作、运行时代码执行（game_eval 支持 await）、节点属性/信号读写、动画、物理、音频、网络、2D/3D 渲染与文件 I/O 等；支持 GDScript 语法/类型校验和 .NET/C# 项目脚手架与脚本生成。由原 godot-mcp（20 个工具）扩展而来，要求 Godot 4.4+，测试于 Godot 4.7。提供无头场景操作与无头导出构建（可接 CI/CD）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 159 个工具覆盖引擎运行时与无头操作两类路径
- game_eval 在运行中的游戏里执行任意 GDScript 并返回值
- validate_script/validate_scripts 无头校验 GDScript 语法与类型错误
- create_project 支持 dotnet:true 生成 .NET/C# 项目脚手架

## 适用场景

- 让 Claude Code / Cursor 等 AI 助手直接操作 Godot 工程与场景
- AI 代理在运行中的游戏里读写节点属性、连接信号、模拟输入做测试
- 无头批校验 git 变更的 GDScript 文件
- 无头触发项目导出构建并接入 CI/CD

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A comprehensive Model Context Protocol (MCP) server that gives AI assistants **full control** over the Godot game en
> L13: The original godot-mcp provided 20 tools for basic project management and scene creation. This fork extends it to *
> L29: - **Correctness and robustness fixes** across the headless scene operations and the runtime interaction server (res

## 星数曲线

```mermaid
xychart-beta
    title "tugcantopaloglu/godot-mcp 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 492 --> 556
    line [506, 508, 497, 510, 512, 513, 512, 515, 518, 519, 520, 521, 522, 525, 528, 530, 542, 547, 549, 551]
```

2026-11-01 506 → 2026-12-04 551（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `04adbd72fab4` · [字段定义](../../DATASET.md)*
