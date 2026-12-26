# mage-knight-digital/MageKnight

⭐ 17 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mage-knight-digital/MageKnight) · 组织维护

**Mage Knight 桌游的开源数字实现与 RL 训练环境**

以三部分组成：确定性 Rust 规则引擎（8 crate、2,300+ 测试、VecDeque 效果队列与四阶段战斗）、React 19 + PixiJS v8 的浏览器六边形地图客户端（WebSocket 连接 mk-server）、以及基于 PyO3 与 Rayon 并行化的 Python 强化学习 SDK，用于训练 PPO/REINFORCE 策略梯度智能体，另含 DFS 战斗搜索 Oracle、TensorBoard 日志与回放查看器。面向单人/合作游玩与游戏 AI 研究两类用途。项目为非商业粉丝作品，不含原版卡牌扫描与美术资源，源码 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 Rust 规则引擎，2,300+ 测试，快照式撤销
- PyO3/Rayon 向量化并行环境训练 PPO/REINFORCE 智能体
- 7 名英雄、120+ 行动卡、72+ 敌人定义的规则覆盖
- DFS 战斗搜索 Oracle 与 TensorBoard 日志、回放查看器

## 适用场景

- 本地或无头终端环境游玩 Mage Knight 单人/合作局
- 用 Python SDK 向量化环境训练策略梯度智能体
- 用战斗搜索 Oracle 与课程评估套件研究组合博弈决策

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Open-source, non-commercial digital implementation and reinforcement learning environment for the Mage Knight board
> L14: **Mage Knight Digital** brings Vlaada Chvátil's acclaimed tactical deck-building and hex-exploration tabletop game 
> L20: 3. **High-Throughput Python RL Environment (`packages/python-sdk`)** — Native **PyO3** bindings (`mk-python`) and *

## 星数曲线

```mermaid
xychart-beta
    title "mage-knight-digital/MageKnight 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 16, 17, 17]
```

2026-12-04 10 → 2026-12-26 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5ae844ebe760` · [字段定义](../../DATASET.md)*
