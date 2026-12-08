# grovegs/BehaviourTree

⭐ 35 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/grovegs/BehaviourTree) · 组织维护

**给 .NET/Unity/Godot 开发者的 C# 行为树框架**

由 Grove Games 开发的 C# 行为树框架，面向游戏 AI 行为开发。核心提供链式 fluent API 组合 Selector、Sequence、Parallel、装饰器与自定义动作节点；附带类型安全 Blackboard（编译期类型检查、值类型不装箱）、可复用子树（ChildTree）。提供 Unity 集成（BehaviourTreeMono 组件与编辑器可视化调试器）与 Godot 集成（GodotBehaviourTree 节点与调试面板），核心无反射与运行时代码生成，兼容 IL2CPP 与 NativeAOT，通过 NuGet 分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fluent builder API 组合节点：Selector/Sequence/Parallel/Cooldown/Inverter 等
- 类型安全 Blackboard：编译期类型检查，值类型存储不装箱
- Unity 可视化调试器：实时节点状态着色、活跃求值路径高亮
- AOT 友好：无反射与运行时代码生成，支持 IL2CPP/NativeAOT

## 适用场景

- 为 Unity 游戏中的 NPC 构建与调试 AI 行为树
- 在 Godot C# 项目里组织角色决策逻辑
- 在纯 .NET 项目中用行为树建模状态切换

## 场景标签

 · 领域:游戏开发/AI 行为框架

## 证据(README 行号)

> L8: A modular, allocation-conscious behaviour tree framework for AI development in C#, with first-class **Unity** and **
> L17: - **Unity integration** — `BehaviourTreeMono` base component plus an editor **Visual Debugger** window with live no
> L18: - **Godot integration** — `GodotBehaviourTree` node plus a debugger panel in the Godot editor.

## 星数曲线

```mermaid
xychart-beta
    title "grovegs/BehaviourTree 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-12-08"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-08 33 → 2026-12-08 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3ca5ea6478f4` · [字段定义](../../DATASET.md)*
