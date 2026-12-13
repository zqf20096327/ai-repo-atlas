# Reisenbug/TerraBlind

⭐ 85 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Reisenbug/TerraBlind) · 个人维护 · 中文 README

**Terraria 游戏内 AI Agent 框架：理解目标并自主行动**

运行于 tModLoader 的实时游戏 Agent 项目，分三层：LLM Agent 负责查询配方与 Wiki、拆解任务为 DAG、编写 JavaScript 行为脚本并准备恢复逻辑；Jev 决策模型（TypeSafe，可切换 OpenAI Decisions）对 Boss 走位、武器选择等做类型化快速判断；游戏执行层负责感知、导航、挖掘、瞄准与逐帧控制。玩家通过聊天框 /tb 指令给出自然语言目标，宿主按游戏状态验收任务完成。提供预编译 .tmod 下载，源码可自行构建，复杂长任务的稳定性仍在迭代。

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

- Code as Policies：LLM 编写 JavaScript 策略脚本，含任务 DAG、后台动作、事件反应与技能库
- 慢/快双循环架构：LLM 规划与 Jev 低延迟判断驱动实时逐帧操作
- 内置 Agent 支持本机 Codex 或 OpenAI 兼容 API 后端
- 单人世界提供可随存档保存的 Bot 队友

## 适用场景

- 在 Terraria 中用自然语言下达采集、合成、Boss 战等目标让 Agent 执行
- 研究实时环境下高层推理与低延迟决策的协作机制
- 以游戏为环境验证 LLM 规划与任务恢复机制

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: TerraBlind 是一个以 Terraria 为载体的实时游戏 Agent 项目，运行于 tModLoader。LLM 负责规划、调查和编写行为脚本，Jev 负责快速情境判断，游戏执行层负责感知、寻路、瞄准与逐帧操作。
> L65: |**LLM Agent**|理解目标、规划和改写策略|查询配方、物品与 Wiki；拆解任务；编写 JavaScript；准备后继和恢复脚本|
> L118: 2. 在模组配置的“内置 Agent”中选择后端：本机 **Codex**，或支持工具调用的 **OpenAI 兼容 API**。

## 星数曲线

```mermaid
xychart-beta
    title "Reisenbug/TerraBlind 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-22", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 78 --> 86
    line [79, 80, 81, 83, 84, 83, 84, 85, 85]
```

2026-11-14 79 → 2026-12-13 85（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b3c60f34a272` · [字段定义](../../DATASET.md)*
