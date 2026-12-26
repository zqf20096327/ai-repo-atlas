# TimSchneider42/tactile-mnist

⭐ 20 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/TimSchneider42/tactile-mnist) · [官网](https://timschneider42.github.io/tactile-mnist/) · 个人维护

**面向触觉主动感知算法的仿真基准套件与数据集**

提供 11 个基于 ap_gym 的仿真触觉主动感知任务，覆盖分类、计数、位姿、质心与体积估计；每个任务中 agent 控制模拟 GelSight Mini 传感器对平台上的物体做触觉探索并输出预测。随附 3D 网格数据集与触觉图像数据集（含 Franka 机器人采集的真实数据），并提供基线训练曲线 CSV 与基于 APPLE 的复现脚本。通过 pip 安装，可选 jax/torch 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个仿真触觉主动感知任务（分类/计数/位姿/质心/体积）
- 提供真实触觉图像数据集（Franka 机器人采集的 3D 打印 MNIST）
- 基线学习曲线 CSV 数据与 APPLE 训练复现脚本
- 任务以 ap_gym 环境实现，pip 可选 jax/torch 后端

## 适用场景

- 为主动触觉感知算法提供统一可比的评测环境
- 使用真实/合成触觉图像数据集训练与验证模型
- 复现论文基线并对比新方法的表现

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L58: Tactile MNIST is a benchmark for learning-based active perception algorithms.
> L67: In addition to the simulated benchmark tasks, this package provides access to a large dataset of real tactile image

## 星数曲线

```mermaid
xychart-beta
    title "TimSchneider42/tactile-mnist 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [20, 19, 20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2b37c1aaedee` · [字段定义](../../DATASET.md)*
