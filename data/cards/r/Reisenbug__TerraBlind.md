# Reisenbug/TerraBlind

⭐ 90 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Reisenbug/TerraBlind) · 个人维护 · 中文 README

**给泰拉瑞亚玩家提供可自然语言指挥的 AI 队友模组**

基于 tModLoader 的泰拉瑞亚 AI Agent 框架，以 .tmod 模组分发。玩家用自然语言下达目标，LLM 主模型负责对话、规划并编写 JavaScript 策略脚本（Code as Policies），Decision 模型负责 Boss 走位等快速现场判断，游戏执行层完成感知、导航、采集与战斗。需分别配置 Codex CLI 或兼容 API 与 OpenAI Decisions/TypeSafe Jev，Decision 调用可能单独计费；复杂长任务的稳定性与失败恢复仍在迭代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 生成 JavaScript 策略脚本，宿主按任务 DAG 依赖与验收结果调度
- Decision 模型驱动 Boss 走位与现场判断，本地闪避代码独立运行
- 任务 DAG、后台动作句柄、版本化技能库与失败恢复证据机制
- 支持多 Bot 分头采矿、钓鱼、建造及模组武器教学

## 适用场景

- 让 AI 队友自动采矿、钓鱼和搭建场地
- Boss 战中用自然语言指挥 Bot 走位配合
- 教 AI 队友使用模组武器参与战斗

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: 带上 AI 队友一起玩泰拉瑞亚。你可以让几个 Bot 分头采矿、钓鱼和搭平台，也可以教一个队友用模组武器，在 Boss 战中直接告诉它该往哪边走。
> L19: **主模型**负责对话、规划和编写行动脚本。默认使用本机已安装并登录的 Codex CLI，也可改用支持工具调用的兼容 API。
> L57: 模型思考需要时间，游戏世界每一帧都在变化。TerraBlind 探索的是：**如何让耗时的高层推理，驱动连贯、及时、能处理变化的实时行动。**

## 星数曲线

```mermaid
xychart-beta
    title "Reisenbug/TerraBlind 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 80 --> 91
    line [81, 83, 84, 83, 84, 85, 86, 88, 90]
```

2026-12-02 81 → 2027-01-01 90（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5b584b2d98ec` · [字段定义](../../DATASET.md)*
