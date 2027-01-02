# jgillick/genesis-forge

⭐ 58 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jgillick/genesis-forge) · [官网](https://genesisforge.io) · 个人维护

**基于 Genesis 仿真器的机器人强化学习训练与部署框架**

构建在 Genesis 物理仿真器上的开源机器人强化学习框架，采用管理器模块化结构组织奖励、观测、动作、指令、地形、接触等训练要素。训练支持 RSL-RL 与 skrl 两种算法库，过程记录 tensorboard 日志并自动录制视频。训练完成后可将策略连同观测/动作处理管线导出为单一 bundle 文件，机器人端用仅依赖 numpy 的 genesis-forge-runtime 包加载执行，可在 Raspberry Pi 上运行。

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

- 管理器模块化配置环境：奖励/观测/动作/指令/地形/接触/事件
- 支持 RSL-RL 与 skrl 训练，自动记录 tensorboard 与训练视频
- 一键导出策略 bundle，机器人端仅用 numpy 回放管线
- 无需 NVIDIA GPU，可选纯 CPU 训练

## 适用场景

- 训练四足/轮式机器人的行走与平衡策略并部署到实机
- 在无 GPU 的普通电脑上做大规模并行仿真训练
- 用游戏手柄直接测试训练好的策略
- 通过课程学习与域随机化提升策略在粗地形上的表现

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Genesis Forge is an open-source reinforcement learning framework for robotics, built on the Genesis physics simulato
> L17: Today, modern robots learn to balance, walk, and manipulate objects using Reinforcement Learning algorithms. You cr
> L100: |**genesis-forge**|your training machine|The framework: managers, MDP functions, environments, and the deployment 

## 星数曲线

```mermaid
xychart-beta
    title "jgillick/genesis-forge 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 62
    line [17, 18, 19, 41, 50, 53, 54, 56, 57, 58, 58]
```

2026-12-04 17 → 2027-01-02 58（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a336556bbb7` · [字段定义](../../DATASET.md)*
