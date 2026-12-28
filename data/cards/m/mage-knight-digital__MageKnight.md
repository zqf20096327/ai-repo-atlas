# mage-knight-digital/MageKnight

⭐ 17 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mage-knight-digital/MageKnight) · 组织维护

**Mage Knight 桌游的开源数字实现与 RL 训练环境**

以 Rust 规则引擎为核心的开源非商业 Mage Knight 桌游数字实现：8-crate 工作区配 2300+ 测试实现确定性规则模拟（效果队列、四阶段战斗、昼夜法术），React 19 + PixiJS v8 浏览器客户端经 WebSocket 与服务器通信，支持单人/合作游玩；另提供 PyO3 绑定的 Python RL 环境与 Rayon 向量化并行环境，用于训练 PPO/REINFORCE 策略梯度智能体，附 DFS 战斗搜索 Oracle、TensorBoard 日志与回放查看器。项目为非商业粉丝作品，不含原版卡牌美术资源。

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

- 确定性 Rust 规则引擎（8 crates，2300+ 测试）与快照回退
- PyO3 + Rayon 向量化并行 RL 环境，支持 PPO/REINFORCE 训练
- 穷举 DFS 战斗搜索 Oracle 与 TensorBoard 日志、回放查看器
- React 19 + PixiJS v8 六边形地图浏览器客户端

## 适用场景

- 在浏览器上单人或合作游玩 Mage Knight 数字版
- 训练和评估游戏 AI 策略梯度智能体
- 将游戏作为顺序决策与组合博弈研究的基准环境
- 本地无头模式批量跑引擎对局与测试

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Open-source, non-commercial digital implementation and reinforcement learning environment for the Mage Knight board
> L20: 3. **High-Throughput Python RL Environment (`packages/python-sdk`)** — Native **PyO3** bindings (`mk-python`) and *

## 星数曲线

```mermaid
xychart-beta
    title "mage-knight-digital/MageKnight 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-28"]
    y-axis "stars" 9 --> 18
    line [10, 11, 12, 13, 14, 16, 17, 17]
```

2026-12-04 10 → 2026-12-28 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `beeaa02d406c` · [字段定义](../../DATASET.md)*
