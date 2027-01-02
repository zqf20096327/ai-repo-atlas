# Smalldy/godot-bridge

⭐ 71 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Smalldy/godot-bridge) · 个人维护

**DSH 插件：让 agent 通过 TCP 驱动并开发 Godot 4 游戏**

面向 AI 辅助游戏开发的 DeepSeek Harness（DSH）原生插件，包含两个组件：GodotBridge 连接运行中的 Godot 4.x 游戏的内置 TCP 交互服务器（127.0.0.1:9090，换行分隔 JSON），提供 17 个 agent 工具，覆盖运行/停止项目、读取调试输出、截图、eval、场景与属性操作、无头静态编辑、脚本校验、导出预设管理等；Task Center 基于 DSH Agent Teams，把请求转为含对齐、实现、独立评审、测试、合并的任务流水线，每张卡在独立 git worktree 中运行并带依赖排序与文件锁。要求 DSH 0.2.2-rc.2+、PATH 中的 node 与 Godot 可执行文件。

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

- 17 个 godot_* 工具经游戏内 TCP 交互服务器操作运行中的 Godot 4.x 游戏
- Task Center 任务流水线：对齐→实现→独立评审→测试→合并，worktree 隔离并行
- 无 MCP 协议、无 Python server、无编辑器插件，游戏侧仅需 McpInteractionServer autoload
- godot_run_project 缺失时自动安装交互服务器 autoload

## 适用场景

- 让 AI agent 检查游戏当前帧、操作并验证改动
- 用任务卡并行推进多项 Godot 开发或调查任务
- 无头模式下做脚本编译校验与项目导出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: GodotBridge is a native **DeepSeek Harness (DSH)** plugin for AI-assisted game development. It includes two compone
> L12: - **GodotBridge** connects to a running **Godot 4.x** game through its in-game TCP server, so the agent can inspect

## 星数曲线

```mermaid
xychart-beta
    title "Smalldy/godot-bridge 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 62 --> 71
    line [63, 64, 63, 64, 66, 68, 70, 70]
```

2026-12-03 63 → 2027-01-02 70（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d6d42fb345d1` · [字段定义](../../DATASET.md)*
