# Elmarath/ExtendedAffiliationSystem

⭐ 3 · C++ · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Elmarath/ExtendedAffiliationSystem) · [官网](https://elmarath.com/docs/extended-affiliation-system) · 个人维护

**UE5 开发者的可配置阵营/敌我判定插件**

面向 Unreal Engine 5 的模块化、数据驱动阵营系统插件，用于判定游戏中 actor 之间的敌我关系。每个阵营是可由策划编辑的 Affiliation Group 数据资产，支持按 Gameplay Tag、显式引用、同队等规则决定关系，可在运行时换阵营，支持多玩家复制、阵营关系预览和控制台调试视图。供 Blueprint-only 项目使用，需 UE5 与 Modular Gameplay 插件，从 Fab 安装或复制到 Plugins 目录，源码安装需编译。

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

- 阵营关系为数据资产，无需硬编码队伍，策划可直接编辑
- 多种关系判定规则（Gameplay Tag/显式引用/同队）及 Blueprint 自定义规则
- 服务器设置阵营并复制到所有玩家的多玩家支持
- 组件同时是 AI Perception 刺激源，附带控制台调试视图

## 适用场景

- 为 RPG 配置派系间的敌友关系
- 实现贿赂守卫、被精神控制的怪物等运行时换阵营玩法
- 多人游戏中同步玩家队伍归属
- 配合 AI Perception 让 NPC 按阵营感知敌我

## 场景标签

 · 领域:游戏开发/引擎插件

## 证据(README 行号)

> L3: A modular, data-oriented affiliation system for Unreal Engine. It decides who is on whose side in your game.
> L18: - **AI Perception ready.** The group member component is also an AI Perception stimuli source.
> L22: - Unreal Engine 5 (developed with 5.9)

## 星数曲线

```mermaid
xychart-beta
    title "Elmarath/ExtendedAffiliationSystem 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `509443924b36` · [字段定义](../../DATASET.md)*
