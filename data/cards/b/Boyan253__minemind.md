# Boyan253/minemind

⭐ 10 · Python · MIT · 推送 2026-07-08 · [GitHub](https://github.com/Boyan253/minemind) · 个人维护

**玩整合包 Minecraft 的自主 AI 玩家：LLM 规划、服务端角色执行**

面向模组版 Minecraft 的自主 AI 玩家：离线读取 FTB Quests 任务书并构建依赖 DAG，由 LLM 规划下一步动作，通过服务端 PlayerEngine 角色实体（Automatone 寻路 + AltoClef 任务链）执行挖矿、合成（含 kubejs 模组配方递归解析中间材料）、物品搬运与战斗，并用库存增量等手段验证执行结果，失败触发重规划。仅支持 Forge 1.20.1，处于早期 alpha，机器 GUI 自动化与任务奖励领取尚未完成。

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

- 离线读取 FTB Quests 任务书生成依赖 DAG，规划器掌握任务前沿
- 支持任意配方（含 kubejs/datapack）并递归解析中间材料
- 库存增量、任务存档读取等结果验证与重规划机制
- 支持 Claude API、Groq 或自接入的其他 LLM 提供方

## 适用场景

- 在整合包中让 AI 角色自主推进任务进度
- 用聊天指令让 AI 角色执行挖矿/合成/搬运目标
- 多人服务器上部署非 OP 权限的 AI 协作角色

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An autonomous AI player for _modded_ Minecraft.**
> L5: MineMind reads your modpack's quest book, plans with an LLM, and sends a
> L31: - **Reads the whole quest book offline.** FTB Quests SNBT → dependency DAG


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dbcaba918957` · [字段定义](../../DATASET.md)*
