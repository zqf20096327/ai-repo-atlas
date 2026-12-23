# mrdav30/GridForge-Unity

⭐ 18 · C# · MIT · 推送 2026-11-06 · [GitHub](https://github.com/mrdav30/GridForge-Unity) · 个人维护

**Unity 网格世界库的场景编排包：配置、调试与示例工作流**

GridForge 体素世界库的 Unity 宿主包：引擎无关的核心逻辑保留在 core 库中，本包负责 Unity 边界，包括序列化配置、场景持有的世界、矩形/六边形、密集/稀疏网格的 Inspector 配置、阻挡物编写、拓扑感知的可视化 gizmos 与日志转发。提供 Standard（含 MemoryPack 依赖）与 Lean（无 MemoryPack）两个互斥变体，要求 Unity 6.3 LTS 及以上，通过 Package Manager 的 git URL 安装，附带 Demo Scene。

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

- 矩形/六边形、密集/稀疏网格的 Inspector 配置与序列化
- Transform/collider/renderer/手动包围盒四种阻挡物编写方式
- GridDebugger、GridTraceVisualizer 场景诊断与轨迹可视化
- Standard 与 Lean 两个包变体按 MemoryPack 依赖二选一

## 适用场景

- 在 Unity 中为模拟或游戏搭建确定性网格世界
- 为关卡场景编写阻挡物并可视化调试网格行为
- 配合 FixedMathSharp 定点数学做帧同步类模拟

## 场景标签

 · 领域:游戏开发/模拟工具

## 证据(README 行号)

> L10: **Scene authoring, inspectors, diagnostics, and samples for the deterministic
> L13: Keep grid behavior in the engine-agnostic core. Use this package host where

## 星数曲线

```mermaid
xychart-beta
    title "mrdav30/GridForge-Unity 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-11-24 19 → 2026-12-23 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8854447c0ba1` · [字段定义](../../DATASET.md)*
