# DeveloperPuneet/NinjaDuel

⭐ 8 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DeveloperPuneet/NinjaDuel) · [官网](https://developerpuneet.github.io/NinjaDuel/) · 个人维护

**单文件浏览器忍者格斗游戏，对手为 Q-learning 自适应 AI**

基于 HTML/CSS/JavaScript 与 Canvas 的 2D 忍者 1v1 格斗游戏，运行于浏览器并以 PWA 形式安装。对手 AI 使用 Q-learning 状态-动作表，观测距离、动作历史、血量与冷却等状态，通过时间差分更新策略，并按本地档案在 localStorage 持久化学习数据。提供可解释的 AI 决策视图与统计画面；另设 Zero Prior 实验模式，对手从零开始仅凭奖励学习。无构建步骤与包依赖，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Q-learning 状态-动作表驱动自适应对手，跨对局持久化学习
- Zero Prior 模式：对手从零知识仅凭奖励学习策略
- AI mind/analysis 视图展示预测、置信度与决策因素
- 无构建步骤与包依赖，支持 PWA 离线运行

## 适用场景

- 浏览器里与自适应学习型 AI 对手进行 1v1 格斗
- 观察 Q-learning 智能体的决策过程与学习进度
- 对比预训练对手与零先验对手的行为差异

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  A fast 1v1 ninja fighting game with one persistent, adaptive Q-learning rival.
> L23: - Single-player 1v1 combat against one balanced, adaptive Q-learning AI
> L97: The enemy uses a Q-learning state-action table:

## 星数曲线

```mermaid
xychart-beta
    title "DeveloperPuneet/NinjaDuel 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-20"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-10 7 → 2026-12-20 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `db1cb51c5b8d` · [字段定义](../../DATASET.md)*
