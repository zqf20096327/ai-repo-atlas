# google-deepmind/mujoco_warp

⭐ 1,707 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google-deepmind/mujoco_warp) · 组织维护

**面向 NVIDIA GPU 的 MuJoCo 物理仿真加速版本**

由 Google DeepMind 与 NVIDIA 在 Newton 项目下维护的 GPU 加速版 MuJoCo 物理仿真器，面向机器人学研究提供高吞吐仿真。支持刚体接触、软体、布料、符号距离场等系统模拟，并内置 GPU 批量渲染器（光线追踪、鱼眼相机、高斯泼溅渲染等）。快速仿真需要 NVIDIA GPU，CPU 仅用于开发调试。对 MuJoCo 的部分积分器、求解器、传感器类型尚未支持，可微性暂不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 加速的 MuJoCo 物理仿真，面向 NVIDIA 硬件
- 支持刚体、软体、布料、SDF 等多种物理系统
- 内置 GPU 批量渲染器，支持多相机、鱼眼与高斯泼溅渲染
- 可作为 MuJoCo 的替代品直接安装使用（部分功能除外）

## 适用场景

- 机器人学研究中的高吞吐 GPU 并行仿真
- 强化学习训练环境的大规模并行物理模拟
- 多并行仿真世界的批量相机渲染

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: MJWarp is a GPU-accelerated version of the MuJoCo physics simulator, designed for NVIDIA hardware. MJWarp delivers h
> L14: MuJoCo Warp requires an NVIDIA GPU for fast simulation but supports CPU for development and debugging.
> L99: * MuJoCo Playground and reaf-sim are the official first-party PyTorch simulation frameworks built by the MuJoCo tea

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/mujoco_warp 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1631 --> 1710
    line [1637, 1638, 1640, 1643, 1646, 1649, 1653, 1658, 1662, 1664, 1667, 1673, 1677, 1680, 1681, 1685, 1689, 1697, 1699, 1701, 1702, 1704]
```

2026-11-17 1,637 → 2026-12-16 1,704（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3a4e40d2053e` · [字段定义](../../DATASET.md)*
