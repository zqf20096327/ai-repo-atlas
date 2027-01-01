# NathanNT/AI-play-clash

⭐ 6 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/NathanNT/AI-play-clash) · 个人维护

**神经网络学习在部落冲突中进攻的研究论文与配套工具**

围绕一篇论文的代码仓库：一个 400 万参数的网络先模仿 AI 生成的攻击脚本，再通过自我对战强化学习，在离线模拟的部落冲突进攻中决定放兵的位置与时序。仓库提供绘制考试（exam）的 make_exam.py 与运行对局的 play_exam.py 两个工具，用户可编写自己的 Python 玩家函数参与测试；论文与训练权重、训练代码不在仓库内。需 Python 3.11+，无需安装依赖。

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

- 模仿学习后自我对战的训练流程，论文记录各阶段三 статист——不对，记录各阶段三星率变化
- make_exam.py 绘制 128 场攻击的考试，play_exam.py 运行玩家对局
- 用户只需写一个 Python 函数即可接入自定义玩家
- 论文与绘图工具公开，代码 MIT、论文 CC BY 4.0

## 适用场景

- 复现论文中的模拟进攻评估流程
- 编写自己的玩家脚本在模拟考试中测试
- 研究模仿学习加强化学习在游戏决策中的应用

## 场景标签

`强化学习` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  One small neural network learns to attack in Clash of Clans: first by copying, then from its own battles. It attack
> L10:  The network learns to attack with Clash Battle Engine : its battles are simulated offline by the game's own combat
> L83: ## Try the tools in a minute

## 星数曲线

```mermaid
xychart-beta
    title "NathanNT/AI-play-clash 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-30 5 → 2027-01-01 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dfb0cfd47df0` · [字段定义](../../DATASET.md)*
