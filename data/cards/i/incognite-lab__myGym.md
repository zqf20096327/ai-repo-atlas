# incognite-lab/myGym

⭐ 55 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/incognite-lab/myGym) · [官网](https://mygym.readthedocs.io/en/latest/) · 组织维护

**给机器人研究者提供仿真训练工具包：用 ProtoAction 组合免手写奖励的任务**

面向机器人仿真训练的 Python 工具包：用户选定机器人、命名物体，将任务写成 ProtoAction 序列（approach/grasp/move/drop/withdraw/rotate/follow/transform），工具包自动生成任务与奖励。5.0 版支持 Bullet 4 的 GPU 物理训练（数千并行世界），提供 PPO/ACKTR/MultiPPO/MultiACKTR 算法，PRAG 生成器可自动从 ProtoAction 组合并检查、训练任务，ProtoAction 库可复用已训练网络。CPU 路径用 PyBullet；GPU 路径需从源码构建 Bullet 4 且仅覆盖 g1 机器人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ProtoAction 序列声明任务，奖励自动生成、无需手写
- Bullet 4 GPU 物理训练，数千并行世界，learner 同卡运行
- PRAG 生成器自动创建、检查并训练任务（16 种组合）
- 内置 16 种机器人（UR/Kuka/Franka/双臂/人形等）配置

## 适用场景

- 在仿真中训练机械臂 pick-and-place 类操作策略
- 用 ProtoAction 组合生成多步长时序任务并自动训练
- 比较单网络 PPO 与每 ProtoAction 一网络的训练效率
- 研究 ProtoAction 库复用网络对训练步数的节省

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L11: myGym is a toolkit for training robots in simulation. Pick a robot, name the objects and write the task as a sequen
> L13: **myGym 5.0 trains on the GPU**: thousands of worlds at once in Bullet 4, with the learner on the same card. A task
> L18: - **GPU algorithms**: PPO, ACKTR, and MultiPPO and MultiACKTR with one network per ProtoAction.

## 星数曲线

```mermaid
xychart-beta
    title "incognite-lab/myGym 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-02 55 → 2027-01-01 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5927574316c6` · [字段定义](../../DATASET.md)*
