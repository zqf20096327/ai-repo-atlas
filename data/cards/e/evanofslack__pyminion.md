# evanofslack/pyminion

⭐ 24 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/evanofslack/pyminion) · [官网](https://pypi.org/project/pyminion/) · 个人维护

**为开发者提供 Dominion 卡牌游戏引擎与 bot 对战模拟库**

Pyminion 是实现 Dominion（领土）卡牌游戏规则与逻辑的 Python 库，提供与游戏引擎交互的 API。它支持命令行人机或人人交互对局，并支持编写自定义 bot（继承 BotDecider 类实现出牌与购买优先级）以及用 Simulator 批量运行上千局统计 bot 胜负表现。需 Python 3.12 以上，通过 PyPI 安装，开发流程使用 uv 管理。README 未涉及机器学习或外部模型调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Dominion 完整规则逻辑并提供引擎交互 API
- 继承 BotDecider 实现 action_priority/buy_priority 自定义 bot 策略
- Simulator 批量模拟对局并输出胜负统计
- 内置 base/intrigue/seaside/alchemy 扩展卡牌

## 适用场景

- 编写自定义 Dominion bot 并批量模拟检验表现
- 在命令行与 bot 进行交互对局
- 对比不同策略 bot 在大量对局中的胜负数据

## 场景标签

 · 领域:游戏/模拟

## 证据(README 行号)

> L7: Pyminion is a library for executing and analyzing games of Dominion.
> L10: games through the command line and simulation of games between bots.
> L56: Simulating multiple games is good metric for determining bot performance.

## 星数曲线

```mermaid
xychart-beta
    title "evanofslack/pyminion 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-21 24 → 2026-12-20 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1d4468752342` · [字段定义](../../DATASET.md)*
