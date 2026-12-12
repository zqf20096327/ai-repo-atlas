# limbonaut/limboai

⭐ 3,187 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/limbonaut/limboai) · [官网](https://limboai.readthedocs.io/) · 个人维护

**为 Godot 4 游戏提供行为树与状态机的 C++ 插件**

开源 C++ 插件，为 Godot Engine 4 提供行为树与分层状态机，用于为游戏中的角色、敌人等 agent 构建复杂 AI 行为。附带编辑器内的行为树编辑器、可视化调试器、Blackboard 数据共享系统、内置类文档，以及含教程的示例工程。支持 GDExtension 方式使用，无需自定义引擎构建，也支持作为 C++ 模块编译；自定义任务可用 GDScript 或 C# 编写。行为树任务与状态机有单元测试覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为树与分层状态机可组合使用，事件驱动的状态转换
- 编辑器内行为树编辑、Blackboard 变量系统与可视化调试器
- GDExtension 分发提供预编译构建，支持 GDScript/C# 自定义任务
- 提供含教程的 demo 工程与单元测试

## 适用场景

- 为 Godot 游戏中的 NPC、敌人编写行为树逻辑
- 用状态机管理游戏角色的状态转换
- 运行时调试检查行为树执行情况
- 通过 demo 教程入门游戏 AI 行为设计

## 场景标签

 · 领域:游戏开发/游戏 AI

## 证据(README 行号)

> L14: **LimboAI** is an open-source C++ plugin for **Godot Engine 4** providing a combination of
> L15: **Behavior Trees** and **State Machines**, which can be used together to create complex AI behaviors.

## 星数曲线

```mermaid
xychart-beta
    title "limbonaut/limboai 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3118 --> 3184
    line [3123, 3124, 3125, 3130, 3132, 3133, 3136, 3137, 3141, 3143, 3148, 3157, 3160, 3163, 3166, 3167, 3170, 3174, 3178, 3179]
```

2026-11-13 3,123 → 2026-12-12 3,179（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d725c3d9aae5` · [字段定义](../../DATASET.md)*
