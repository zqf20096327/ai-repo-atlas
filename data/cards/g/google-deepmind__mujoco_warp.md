# google-deepmind/mujoco_warp

⭐ 1,704 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google-deepmind/mujoco_warp) · 组织维护

**面向 NVIDIA GPU 的 MuJoCo 物理仿真加速版本**

由 Google DeepMind 与 NVIDIA 维护的 Newton 项目组成部分，将 MuJoCo 物理仿真器移植到 NVIDIA GPU 上运行，面向机器人学研究提供高吞吐仿真。支持刚体接触、软体、布料、符号距离场等系统；包含 GPU 批量渲染器，支持网格、高度场、鱼眼相机、高斯泼溅等渲染能力，可选 OptiX 硬件光线追踪。CPU 仅用于开发调试；相对 MuJoCo 存在积分器、求解器、部分传感器等特性差异，可微性尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可作 MuJoCo 的 drop-in 替代（存在少量特性差异）
- GPU 批量渲染器支持每秒数百万帧的多世界相机渲染
- 可选 OptiX 硬件光线追踪后端
- 与 PyTorch（Playground/reaf-sim/Isaac Lab）及 JAX（MJX）生态集成

## 适用场景

- 机器人研究中的 GPU 并行物理仿真
- 强化学习训练环境的加速仿真
- 多世界并行相机渲染数据生成

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: MJWarp is a GPU-accelerated version of the MuJoCo physics simulator, designed for NVIDIA hardware. MJWarp delivers h
> L14: MuJoCo Warp requires an NVIDIA GPU for fast simulation but supports CPU for development and debugging.
> L95: There are many ways to use MuJoCo Warp in your projects. In many cases, you can directly install and use MJWarp as 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ce51053bd574` · [字段定义](../../DATASET.md)*
