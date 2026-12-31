# fangvv/UAV-DDPG

⭐ 733 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/fangvv/UAV-DDPG) · [官网](https://fangvv.github.io/UAV-DDPG/) · 组织维护 · 中文 README

**UAV 辅助移动边缘计算卸载优化的 DDPG 算法论文源码**

论文《Computation Offloading Optimization for UAV-assisted Mobile Edge Computing》的配套源码：模拟无人机为用户设备提供任务卸载服务的 MEC 环境，用 DDPG 联合优化用户调度、卸载比例、无人机飞行角度与速度以最小化最大处理延迟。含环境仿真器（信道/能耗模型）、DDPG 智能体（经验回放、软目标更新）、状态归一化模块、DQN 基线及两组消融实验变体。依赖 TensorFlow 1.x，面向复现该研究的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UAV-MEC 环境仿真器：信道模型、能耗模型、LOS/NLOS 标记
- DDPG 智能体：经验回放、软目标更新、连续动作空间
- 附带 DQN 基线与去探索噪声/去状态归一化两个消融变体
- 提供状态空间、动作空间与超参数的完整文档

## 适用场景

- 复现论文中的 UAV 计算卸载 DDPG 实验
- 在此基础上研究移动边缘计算卸载策略
- 作为强化学习连续控制问题的参考实现

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L7: This is the source code for our paper: **Computation Offloading Optimization for UAV-assisted Mobile Edge Computing:
> L25: ├── DDPG/                              # DDPG algorithm (main algorithm)
> L132: # Install dependencies (TensorFlow 1.x required)

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/UAV-DDPG 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-31"]
    y-axis "stars" 730 --> 734
    line [731, 732, 733, 732, 733, 733]
```

2026-12-01 731 → 2026-12-31 733（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f7e90a03932e` · [字段定义](../../DATASET.md)*
