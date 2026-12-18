# google-deepmind/mujoco_warp

⭐ 1,715 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/google-deepmind/mujoco_warp) · 组织维护

**面向机器人研究的 GPU 加速 MuJoCo 物理仿真器**

MuJoCo 物理仿真器的 GPU 加速实现，由 Google DeepMind 与 NVIDIA 在 Newton 项目下维护，面向机器人研究提供高吞吐仿真。覆盖刚体接触、软体、布料、符号距离场等物理系统；提供与 MuJoCo 的 API 兼容（部分求解器/积分器/执行器特性除外），可作为 drop-in 替换使用；内置 GPU 批量渲染器支持光线追踪、鱼眼相机与多相机异构配置。需要 NVIDIA GPU 以获得快速仿真，CPU 仅用于开发调试。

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

- 面向 NVIDIA GPU 的高吞吐物理仿真，CPU 模式用于开发调试
- 与 MuJoCo API 兼容，可作为 drop-in 替换（有部分特性例外清单）
- GPU 批量渲染器支持光线追踪、鱼眼投影、多相机异构配置
- 支持通过 Warp 进行实验性可微分仿真

## 适用场景

- 机器人研究中的大规模并行物理仿真与 RL 训练环境
- 渲染多并行仿真世界的相机画面用于数据采集
- 将现有 MuJoCo 工程迁移到 GPU 加速后端

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: MJWarp is a GPU-accelerated version of the MuJoCo physics simulator, designed for NVIDIA hardware. MJWarp delivers h
> L14: MuJoCo Warp requires an NVIDIA GPU for fast simulation but supports CPU for development and debugging.

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/mujoco_warp 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1633 --> 1722
    line [1640, 1643, 1646, 1649, 1653, 1658, 1662, 1664, 1667, 1673, 1677, 1680, 1681, 1685, 1689, 1697, 1699, 1701, 1702, 1704, 1707, 1715]
```

2026-11-19 1,640 → 2026-12-18 1,715（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8f02db4a961f` · [字段定义](../../DATASET.md)*
