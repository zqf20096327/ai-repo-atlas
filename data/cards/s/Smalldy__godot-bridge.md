# Smalldy/godot-bridge

⭐ 63 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Smalldy/godot-bridge) · 个人维护 · 中文 README

**让 AI agent 通过 TCP 驱动 Godot 游戏开发的 DSH 插件**

GodotBridge 是 DeepSeek Harness (DSH) 的原生插件，含两个组件：GodotBridge 通过 Godot 4.x 游戏内置的 TCP 交互服务器（127.0.0.1:9090，换行分隔 JSON）让 agent 检查当前帧、操作游戏、验证改动，并提供脚本/场景/资源创建编辑与 headless 导出等约 20 个工具；Task Center 基于 DSH Agent Teams，把请求拆为需求对齐、实现、独立评审、测试、合并的任务流水线，每张卡运行在独立 git worktree，支持依赖排序与文件锁并行。要求 DSH Desktop/Web、node 在 PATH、已注册 McpInteractionServer 的 Godot 4.x 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过游戏内 TCP 服务器原生驱动 Godot 4.x，无需 MCP 协议、Python 服务器或编辑器插件
- 提供 godot_run_project、godot_command、godot_export_project 等 20 个 agent 工具，含 16 种 headless 静态操作
- Task Center 将请求转为含独立评审与测试的任务流水线，git worktree 隔离与文件锁支持并行
- godot_run_project 可在缺失时自动安装 McpInteractionServer autoload

## 适用场景

- 在 DSH 中让 agent 检查运行中的 Godot 游戏画面并操作验证改动
- 通过任务卡流水线自动完成 Godot 功能开发、评审、测试与合并
- 用 headless 工具批量做 GDScript 编译检查、场景编辑与导出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: GodotBridge is a native **DeepSeek Harness (DSH)** plugin for AI-assisted game development. It ships as two compone
> L27: Native **DeepSeek Harness (DSH)** plugin that launches and drives a running **Godot 4.x** game through its in-game 
> L97: - **DSH 0.2.2-rc.2 or newer** on Desktop or Web (the named-subagent / AgentTeam refactor is the minimum); CLI-only 

## 星数曲线

```mermaid
xychart-beta
    title "Smalldy/godot-bridge 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 39 --> 66
    line [41, 51, 53, 57, 58, 60, 61, 63, 64, 63, 63]
```

2026-11-06 41 → 2026-12-06 63（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5f1b4a9cbd07` · [字段定义](../../DATASET.md)*
