# grovegs/BehaviourTree

⭐ 38 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/grovegs/BehaviourTree) · 组织维护

**C# 游戏 AI 行为树框架，支持 Unity/Godot/.NET**

面向游戏 AI 的 C# 行为树框架：节点具备完整生命周期（Enter/Tick/Abort/Exit）、类型化上下文，树以嵌套调用方式构建，Tick 过程零内存分配。通过 [BehaviourNode] 特性生成构建器方法，内置 Selector/Sequence/Parallel/Cooldown 等 20 余种节点，附带 Roslyn 分析器检查用法错误，提供 Unity 与 Godot 的可视化调试器，并附基准测试数据与 1.x 迁移指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tick/Start/Stop 零内存分配（附 .NET 10 与 IL2CPP 基准数据）
- [BehaviourNode] 源生成器自动生成构建器方法，支持依赖注入解析服务
- Unity 可视化调试器与 Godot 编辑器调试面板
- AOT 友好，支持 IL2CPP 与 NativeAOT

## 适用场景

- 为 Unity 或 Godot 游戏中的 NPC 编写行为决策逻辑
- 需要零 GC 分配的行为树运行时以避免游戏中卡顿
- 用可视化调试器在运行时查看行为树的活跃路径

## 场景标签

 · 领域:游戏开发/AI 决策

## 证据(README 行号)

> L3: A behaviour tree framework for AI in C#, with **Unity** and **Godot** integrations. Nodes have a clear lifecycle and
> L10: ## Features
> L18: - **Unity integration**: dependency injection, settings, a visual debugger and an on-device view.

## 星数曲线

```mermaid
xychart-beta
    title "grovegs/BehaviourTree 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-12-04 35 → 2027-01-02 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `276048e19365` · [字段定义](../../DATASET.md)*
