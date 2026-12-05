# swarm-subnet/swarm

⭐ 45 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/swarm-subnet/swarm) · [官网](https://swarm124.com/) · 组织维护

**无人机自主导航 AI 竞技场：训练模型并上榜**

Swarm 是运行在 Bittensor 网络（Subnet 124）上的开放竞赛平台：参与者训练无人机导航模型，通过 CLI 在本地模拟器中打包、评测（swarm benchmark），提交后在公开排行榜上于每 14 天周期生成的数千个新世界（城市/森林/山地等地图）中竞技评分。每周期一个模型仅有一次计分提交机会。当前任务 Swarm Sentinel 为太阳能园区巡逻与入侵者检测，评分涵盖检测、覆盖、飞行三项；奖励由网络按 King of the Hill 机制支付。提供验证者运行指南与开源实体无人机 Langostino 的搭建说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 全流程：swarm doctor/package/benchmark/visualize/report
- 每 14 天周期用新种子生成 1,000–2,000 个地图防止记忆化
- 本地评测与验证者使用同一模拟器与评分路径
- 提供开源 3D 打印实体无人机 Langostino 的完整搭建指南

## 适用场景

- 训练并提交无人机导航/检测模型参与排行榜竞赛
- 在本地模拟器中迭代评测自己的模型
- 用自己的硬件运行验证者参与网络评分
- 按开源指南搭建可自主飞行的实体无人机

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: **Swarm is the open arena that settles it.** Anyone can train a drone pilot, submit it, and watch it compete on a p
> L58:  Depth Camera what's in front of it
> L71: In the rescue missions the drone sees the world through a depth camera, can ask for a colour picture, and knows its

## 星数曲线

```mermaid
xychart-beta
    title "swarm-subnet/swarm 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-29", "2026-12-05"]
    y-axis "stars" 38 --> 46
    line [42, 39, 43, 44, 45, 45]
```

2026-11-02 42 → 2026-12-05 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `463e727cc8c3` · [字段定义](../../DATASET.md)*
