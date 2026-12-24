# mrdav30/GridForge

⭐ 22 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mrdav30/GridForge) · [官网](https://mrdav30.github.io/GridForge/) · 个人维护

**.NET 游戏与仿真开发者的确定性体素网格系统**

面向 .NET 游戏、仿真与工具开发者，提供确定性的体素世界构建能力：使用定点坐标进行位置吸附，支持矩形与六棱柱网格单元的查询，可存储完整体积或稀疏区域，并将相邻网格接入显式的 GridWorld。功能包括按优先级注册地形与叠加层、线条与形状追踪、邻近占用者追踪、阻挡物应用、在体素上附加类型化状态等。通过 NuGet 安装，目标 .NET Standard 2.1 与 .NET 10，提供 Standard 与 Lean 两种配置，并含 Unity 相关文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定点坐标实现确定性位置吸附与网格查询
- 支持矩形与六棱柱（hex-prism）网格单元
- 支持完整体积存储与稀疏区域存储，可跨网格流式衔接
- 提供引擎中立的几何与变更诊断接口

## 适用场景

- 游戏中的空间划分、寻路与物理网格管理
- 需要确定性结果的仿真系统（如 lockstep 联机）
- 在 Unity 项目中使用确定性体素世界

## 场景标签

 · 领域:游戏开发/仿真基础设施

## 证据(README 行号)

> L13: GridForge gives .NET game, simulation, and tooling developers deterministic
> L26: dotnet add package GridForge

## 星数曲线

```mermaid
xychart-beta
    title "mrdav30/GridForge 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-24"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `440cd685c56d` · [字段定义](../../DATASET.md)*
