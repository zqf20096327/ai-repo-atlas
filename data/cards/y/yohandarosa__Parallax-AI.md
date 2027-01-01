# yohandarosa/Parallax-AI

⭐ 4 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yohandarosa/Parallax-AI) · 个人维护

**iOS 端 AI 引导的 3D 星空漫游应用：端上模型决定看哪颗星**

面向 iOS 用户的天文探索应用：内置 331,312 个 ESA Gaia GCNS 恒星的三维坐标与 1,571 颗系外行星数据，用 Metal 渲染星场并提供点击漫游。AI 机制包括：将探索建模为排序问题，由 Swift 检索提出最多 11 个候选目的地，经端上部署的 FunctionGemma 270M（rank-8 LoRA，21,504 可训练参数，96.4 MiB INT8 文件）打分；另有 LinUCB 策略根据停留/退出行为在本地更新排序。设置中也可切换本地规则或 Apple Intelligence。需在 Xcode 26+ 打开工程运行，支持 iOS 17+ 模拟器与真机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端上运行 FunctionGemma 270M LoRA 适配器（96.4 MiB INT8）为候选视图排序
- LinUCB 策略根据访问时长与退出行为本地更新推荐
- Gaia GCNS 331,312 恒星 3D 坐标与 1,571 系外行星目录打包进应用
- 单自定义 UIView + Metal，星场保持一次 draw call

## 适用场景

- 在 iPhone 上漫游真实 Gaia 星表并飞抵 TRAPPIST-1 等系统
- 查看 AI 引导如何为下一站打分与选择
- 在 AI Inspector 中观察端上模型的决策过程

## 场景标签

 · 领域:天文/移动应用

## 证据(README 行号)

> L8:  An on-device AI agent that decides what to show, where to go and how to present it.
> L37: I framed exploration as a ranking problem. Swift searches **331,312 Gaia sources** and proposes up to **11 destinat
> L39: I trained a rank-8 LoRA adapter on the last MLP projection of FunctionGemma 270M IT. Caching frozen activations let

## 星数曲线

```mermaid
xychart-beta
    title "yohandarosa/Parallax-AI 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e0ce769bad98` · [字段定义](../../DATASET.md)*
