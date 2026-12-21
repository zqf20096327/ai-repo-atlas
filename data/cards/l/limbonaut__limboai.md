# limbonaut/limboai

⭐ 3,207 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/limbonaut/limboai) · [官网](https://limboai.readthedocs.io/) · 个人维护

**为 Godot 4 提供行为树与状态机的游戏 AI 插件**

面向 Godot Engine 4 的开源 C++ 插件，提供行为树与分层状态机两种机制，可组合使用以构建游戏代理（角色、敌人）的行为逻辑。附带行为树编辑器、内置类文档、可视化调试器、Blackboard 数据共享系统与含教程的演示项目；支持 GDScript 与 C# 编写自定义任务。可通过 GDExtension 预编译构建使用，也可编译为 Godot 模块；HSM 的状态机设置需代码完成，无 GUI 编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为树与分层状态机（HSM）可组合使用
- 编辑器内行为树编辑、可视化调试器与性能监控
- Blackboard 系统支持任务间数据共享与变量绑定
- GDExtension 方式使用，无需自定义引擎构建，支持 GDScript/C#

## 适用场景

- 为游戏中的角色和敌人构建模块化行为逻辑
- 在编辑器中可视化调试运行中的行为树
- 用状态机与行为树结合实现反应式 AI
- 通过演示项目与教程学习行为树

## 场景标签

 · 领域:游戏开发/引擎插件

## 证据(README 行号)

> L14: **LimboAI** is an open-source C++ plugin for **Godot Engine 4** providing a combination of
> L15: **Behavior Trees** and **State Machines**, which can be used together to create complex AI behaviors.
> L84: - **GDExtension:** LimboAI can be used as extension. Custom engine builds are not necessary.

## 星数曲线

```mermaid
xychart-beta
    title "limbonaut/limboai 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3130 --> 3214
    line [3137, 3141, 3143, 3148, 3157, 3160, 3163, 3166, 3167, 3170, 3174, 3178, 3179, 3187, 3190, 3192, 3195, 3197, 3199, 3201, 3203, 3207]
```

2026-11-22 3,137 → 2026-12-21 3,207（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4cbf5893c59f` · [字段定义](../../DATASET.md)*
