# fangvv/UAV-DDPG

⭐ 733 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/fangvv/UAV-DDPG) · [官网](https://fangvv.github.io/UAV-DDPG/) · 组织维护 · 中文 README

**无人机辅助边缘计算卸载优化的 DDPG 论文复现代码**

论文《Computation Offloading Optimization for UAV-assisted Mobile Edge Computing: A Deep Deterministic Policy Gradient Approach》的源代码：用 DDPG 联合优化用户调度、任务卸载比例与无人机飞行角度/速度，以最小化最大处理延迟。仓库提供无人机-信道-能耗环境模拟器（UAVEnv）、带经验回放与软目标更新的 DDPG agent、状态归一化模块、DQN 基线及两个消融变体，依赖 TensorFlow 1.X/NumPy/Matplotlib，以训练脚本形式运行。作者为论文研究者，面向复现实验的研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含环境模拟器（信道模型、能耗模型、LOS/NLOS 判定）
- DDPG agent 带经验回放与软目标更新，附完整网络结构与超参数
- 提供 DQN 离散动作基线与两个消融实验变体
- 中英双语论文简介与 BibTeX 引用信息

## 适用场景

- 复现论文中无人机辅助 MEC 卸载优化实验
- 在自建 UAV 环境上运行 DDPG 强化学习训练
- 作为 DRL 计算卸载研究的参考实现

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: This is the source code for our paper: **Computation Offloading Optimization for UAV-assisted Mobile Edge Computing:
> L27: ├── DDPG/                              # DDPG algorithm (main algorithm)
> L73: **Reward:** `-delay`, i.e., the negative of the maximum processing delay. The algorithm minimizes the maximum delay

## 星数曲线

```mermaid
xychart-beta
    title "fangvv/UAV-DDPG 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-24", "2027-01-02"]
    y-axis "stars" 730 --> 734
    line [731, 732, 733, 732, 733, 733]
```

2026-12-03 731 → 2027-01-02 733（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `67394e66b47f` · [字段定义](../../DATASET.md)*
