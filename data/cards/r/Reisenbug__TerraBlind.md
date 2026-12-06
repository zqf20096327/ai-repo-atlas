# Reisenbug/TerraBlind

⭐ 84 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Reisenbug/TerraBlind) · 个人维护 · 中文 README

**在 Terraria 中运行实时 AI Agent 的 tModLoader 模组框架**

运行于 tModLoader 的实时游戏 Agent 框架：LLM Agent 负责调查世界、查询配方与 Wiki、构建任务 DAG 并编写 JavaScript 行为脚本；Jev 决策模型（TypeSafe）在结构化候选中快速作出走位与武器选择；游戏执行层负责感知、寻路、瞄准与逐帧操作。玩家用 /tb 自然语言指令下达目标，宿主按游戏状态验证任务完成。需 Terraria 1.4.4.9 对应的 tModLoader，后端支持本机 Codex 或 OpenAI 兼容 API；复杂长任务的稳定性与失败恢复仍在迭代。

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

- Code as Policies：LLM 编写并修订在游戏内执行的 JavaScript 策略
- 任务 DAG 按真实库存、装备、击杀等游戏状态验收
- Jev 决策模型支撑大师模式肉前全 Boss 战与普通战斗/PvP
- 提供独立开发客户端与分层日志（jump_trace/events/runs）

## 适用场景

- 用自然语言让 AI 代玩 Terraria：采集、制作、准备并挑战 Boss
- 研究慢速 LLM 规划驱动实时游戏行动的架构
- 为游戏 AI 自动化开发寻路与战斗执行机制

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: TerraBlind 是一个以 Terraria 为载体的实时游戏 Agent 项目，运行于 tModLoader。LLM 负责规划、调查和编写行为脚本，Jev 负责快速情境判断，游戏执行层负责感知、寻路、瞄准与逐帧操作。
> L53: |**LLM Agent**|理解目标、规划和改写策略|查询配方、物品与 Wiki；拆解任务；编写 JavaScript；准备后继和恢复脚本|
> L105: 1. 安装 Terraria 与对应版本的 tModLoader，启用 TerraBlind。

## 星数曲线

```mermaid
xychart-beta
    title "Reisenbug/TerraBlind 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-22", "2026-12-05", "2026-12-06"]
    y-axis "stars" 78 --> 85
    line [79, 80, 81, 83, 84]
```

2026-11-14 79 → 2026-12-06 84（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `12ba30ca472c` · [字段定义](../../DATASET.md)*
