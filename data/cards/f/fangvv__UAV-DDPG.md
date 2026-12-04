# fangvv/UAV-DDPG

⭐ 731 · Python · 推送 2026-12-02 · [GitHub](https://github.com/fangvv/UAV-DDPG) · [官网](https://fangvv.github.io/UAV-DDPG/) · 个人维护 · 中文 README

**研究者复现无人机辅助边缘计算卸载的 DDPG 算法**

论文《Computation Offloading Optimization for UAV-assisted Mobile Edge Computing》的源码，实现基于 DDPG 的计算卸载策略：联合优化用户调度、任务卸载比例、无人机飞行角度与速度，以最小化最大处理延迟。仓库包含 UAV 环境仿真器（信道/能耗模型）、DDPG agent、状态归一化模块、DQN 基线及两组消融变体。面向移动边缘计算与无人机通信方向的科研人员，需 TensorFlow 1.x，README 提供依赖安装与运行方式，并附 Wireless Networks 论文引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DDPG agent 含经验回放与软目标更新
- UAV 环境仿真器建模信道、能耗与 LOS/NLOS 阻挡
- 提供 DQN 基线与行为噪声/状态归一化消融变体
- 状态归一化模块按最大值归一到 [0,1]

## 适用场景

- 复现无人机辅助 MEC 计算卸载优化的论文实验
- 作为 DDPG 在连续动作空间资源调度问题上的参考实现
- 对比 DDPG 与 DQN 基线在处理延迟上的差异

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L5: This is the source code for our paper: **Computation Offloading Optimization for UAV-assisted Mobile Edge Computing:
> L13: ## Required software
> L71: ### DDPG (`ddpg_algo.py`)

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/UAV-DDPG 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-21", "2026-12-04"]
    y-axis "stars" 725 --> 733
    line [727, 726, 727, 728, 730, 731, 732, 731, 731]
```

2026-11-01 727 → 2026-12-04 731（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `59b3a68b4861` · [字段定义](../../DATASET.md)*
