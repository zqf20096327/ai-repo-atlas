# limbonaut/limboai

⭐ 3,201 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/limbonaut/limboai) · [官网](https://limboai.readthedocs.io/) · 个人维护

**给 Godot 4 游戏开发者的行为树与状态机插件**

面向 Godot Engine 4 的开源 C++ 插件，提供行为树与分层状态机两种机制，用于为游戏中的角色/敌人等 agent 构建复杂行为。附带行为树编辑器、内置类文档、可视化调试器、Blackboard 数据共享系统，以及含教程的 demo 工程。支持 GDExtension 方式使用，无需自编引擎；也可作为 C++ 模块编译进引擎；自定义任务可用 GDScript 或 C# 编写。HSM 状态机无 GUI 编辑器，需代码完成初始化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为树编辑器与可视化调试器，可检查运行中场景的 BT 执行
- Blackboard 系统支持任务间数据共享、作用域与变量绑定
- 分层状态机（HSM）基于事件驱动，可与行为树通过 BTState 组合
- 以 GDExtension 共享库或 C++ 模块两种形式提供，任务/状态支持 GDScript

## 适用场景

- 为游戏中的敌人/NPC 设计模块化的行为树
- 用分层状态机管理角色状态与事件驱动的转换
- 借助 demo 工程的教程入门行为树
- 在运行中的场景里用可视化调试器排查行为问题

## 场景标签

 · 领域:游戏开发/游戏AI工具

## 证据(README 行号)

> L14: **LimboAI** is an open-source C++ plugin for **Godot Engine 4** providing a combination of
> L15: **Behavior Trees** and **State Machines**, which can be used together to create complex AI behaviors.
> L16: It comes with a behavior tree editor, built-in documentation, visual debugger, extensive demo project with a tutori

## 星数曲线

```mermaid
xychart-beta
    title "limbonaut/limboai 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3127 --> 3205
    line [3133, 3136, 3137, 3141, 3143, 3148, 3157, 3160, 3163, 3166, 3167, 3170, 3174, 3178, 3179, 3187, 3190, 3192, 3195, 3197, 3199]
```

2026-11-19 3,133 → 2026-12-18 3,199（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `59238eff4d9f` · [字段定义](../../DATASET.md)*
