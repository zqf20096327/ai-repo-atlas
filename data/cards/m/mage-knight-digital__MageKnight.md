# mage-knight-digital/MageKnight

⭐ 19 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mage-knight-digital/MageKnight) · 组织维护

**Mage Knight 桌游的开源数字实现与强化学习环境**

以非商业粉丝项目形式数字实现 Mage Knight 桌游：确定性 Rust 规则引擎（8 个 crate、2,300+ 测试）、React 19 + PixiJS v8 浏览器客户端（WebSocket 通信）、以及 PyO3 绑定的 Python 强化学习 SDK，支持 Rayon 向量化并行环境训练 PPO/REINFORCE 智能体，附带 DFS 战斗搜索 Oracle、TensorBoard 日志与回放查看器。面向单人/合作游玩与游戏 AI 研究者；游戏美术资源不入库，需 Rust 与 Bun 工具链。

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

- 确定性 Rust 规则引擎，2,300+ 测试，支持快照撤销
- PyO3 + Rayon 向量化 RL 环境与 DFS 战斗搜索 Oracle
- 浏览器客户端由引擎 LegalActionSet 驱动全部合法操作
- 实现 7 名英雄、120+ 行动卡、72+ 敌人定义与 4 阶段战斗

## 适用场景

- 在浏览器或终端游玩 Mage Knight 单人/合作局
- 为序列决策与组合博弈 AI 研究训练 PPO/REINFORCE 智能体
- 用回放查看器与 TensorBoard 分析对局与训练指标

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Open-source, non-commercial digital implementation and reinforcement learning environment for the Mage Knight board
> L14: **Mage Knight Digital** brings Vlaada Chvátil's acclaimed tactical deck-building and hex-exploration tabletop game 
> L20: 3. **High-Throughput Python RL Environment (`packages/python-sdk`)** — Native **PyO3** bindings (`mk-python`) and *

## 星数曲线

```mermaid
xychart-beta
    title "mage-knight-digital/MageKnight 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 20
    line [10, 11, 12, 13, 14, 16, 17, 19, 19]
```

2026-12-04 10 → 2027-01-02 19（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `48c14b0f53b9` · [字段定义](../../DATASET.md)*
