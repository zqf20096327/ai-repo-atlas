# google-deepmind/mujoco_warp

⭐ 1,779 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google-deepmind/mujoco_warp) · 组织维护

**面向 NVIDIA GPU 的 MuJoCo 物理仿真加速版，服务机器人研究**

MuJoCo 物理仿真器的 GPU 加速实现，由 Google DeepMind 与 NVIDIA 在 Newton 项目下维护，面向机器人研究提供高吞吐仿真。支持刚体接触、软体、布料、符号距离场等系统；提供 PyPI 安装、浏览器教程与本地人形机器人示例；可作为 MuJoCo 的 drop-in 替代使用，并与 PyTorch（Playground、Isaac Lab、mjlab）和 JAX（MJX）生态集成。附批量渲染器与 nightly 基准测试；部分求解器、积分器与 Flex 特性尚不支持。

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

- GPU 加速物理仿真，支持刚体/软体/布料/SDF 等系统
- 可作为 MuJoCo 的 drop-in 替代（有特性差异清单）
- GPU 批量渲染器：多相机、鱼眼畸变、高斯泼溅渲染
- 与 PyTorch（Isaac Lab/Playground/mjlab）和 JAX（MJX）生态集成

## 适用场景

- 机器人 RL 训练中的 GPU 并行物理仿真
- 批量渲染大量并行仿真世界的相机画面
- 用 nightly 基准评估仿真吞吐
- 将现有 MuJoCo 项目迁移到 GPU 运行

## 场景标签

 · 领域:机器人/物理仿真

## 证据(README 行号)

> L8: MJWarp is a GPU-accelerated version of the MuJoCo physics simulator, designed for NVIDIA hardware. MJWarp delivers h
> L95: There are many ways to use MuJoCo Warp in your projects. In many cases, you can directly install and use MJWarp as 
> L99: * MuJoCo Playground and reaf-sim are the official first-party PyTorch simulation frameworks built by the MuJoCo tea

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/mujoco_warp 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1656 --> 1790
    line [1667, 1673, 1677, 1680, 1681, 1685, 1689, 1697, 1699, 1701, 1702, 1704, 1707, 1715, 1718, 1721, 1723, 1726, 1731, 1737, 1740, 1744, 1745, 1756, 1775, 1779]
```

2026-12-02 1,667 → 2027-01-01 1,779（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d8a19b365110` · [字段定义](../../DATASET.md)*
