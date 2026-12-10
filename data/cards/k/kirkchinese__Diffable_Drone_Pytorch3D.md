# kirkchinese/Diffable_Drone_Pytorch3D

⭐ 11 · Jupyter Notebook · GPL-3.0 · 推送 2026-08-29 · [GitHub](https://github.com/kirkchinese/Diffable_Drone_Pytorch3D) · 个人维护 · 中文 README

**可微分仿真无人机避障训练器：梯度下降训练视觉飞行策略**

基于 PyTorch3D 对 DiffPhysDrone 的独立复现与扩展：将 3D 渲染、气动力学与碰撞检测全部做成可微分，深度图输入策略网络（CNN+GRU 等 10 种架构），损失直接反向传播训练避障策略，替代强化学习路线。加入 CMA-ES 超参优化、深度/LiDAR 融合、动态障碍物、多机渲染，附 22 组实验结果与 TensorBoard/checkpoint 训练基础设施。需 Python 3.10+ 与 CUDA GPU，面向机器人学习研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端可微分仿真管线：梯度从损失穿过物理与渲染直达策略参数
- 10 种策略架构、深度/LiDAR/融合三种传感器模态
- CMA-ES 四种超参优化模式与 GDecay+梯度裁剪+EMA 稳定化
- 纯 PyTorch3D 实现，无需 CUDA 自定义编译

## 适用场景

- 研究可微分物理仿真训练无人机避障策略
- 复现或扩展 DiffPhysDrone 类可微训练方法
- 对比不同策略架构、传感器模态与损失设计的实验

## 场景标签

 · 领域:机器人/仿真训练

## 证据(README 行号)

> L8: > **用梯度下降代替强化学习。** 让一架无人机仅凭一台深度相机，学会在密集障碍中自主穿梭——整条仿真管线（渲染 · 物理 · 控制）端到端可微分，策略直接从任务目标习得，无需强化学习、无需人类示教。
> L35: **DiffDrone-PyTorch3D** 训练一个神经网络，让无人机仅凭前视深度相机在障碍物密集的环境中自主飞行。整个仿真器——3D 渲染、气动力学、碰撞检测——都是可微分的，策略网络直接通过梯度下降从任务目标中学习。
> L39: **与 DiffPhysDrone 的关系。** 核心算法——GDecay 梯度衰减、Verlet 积分动力学、端到端训练循环——源自 DiffPhysDrone (Zhang et al., 2025)。本项目使用纯 PyTor

## 星数曲线

```mermaid
xychart-beta
    title "kirkchinese/Diffable_Drone_Pytorch3D 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-10 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a6a2bebdce99` · [字段定义](../../DATASET.md)*
