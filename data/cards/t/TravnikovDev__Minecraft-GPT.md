# TravnikovDev/Minecraft-GPT

⭐ 15 · TypeScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/TravnikovDev/Minecraft-GPT) · [官网](https://minecraft-gpt.com) · 个人维护

**Minecraft Java 版的自主 AI 伴侣：自己玩 Minecraft 并听主人指令**

以 mineflayer 为基础的 Minecraft 机器人，以玩家身份加入服务器：自主模式下从木器工具起步，建造村庄、挖矿、进入下界并讨伐末影龙；同时只听 `OWNER_USERNAME` 玩家的聊天指令。模型通过读取机器人日记制定每日计划并处理普通聊天请求，代码负责移动、建造与战斗等具体动作。模型输出经 Zod schema 校验（strict 工具调用），并设有月度预算上限 `LLM_MONTHLY_CAP_USD`。需 Bun 1.3+、Minecraft Java 服务器与 OpenAI API key，不支持 Node.js 之外的运行时说明未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自主完成从木器工具到击败末影龙的游戏进程
- 模型读日记做每日计划，无计划或预算耗尽时按里程碑自主行动
- 条件反射机制处理苦力怕、溺水、落砂与战斗，无需等待模型回复
- 通过 Chat Completions 与 Responses API 进行工具调用，Zod strict 校验

## 适用场景

- 在我的世界里养一个会自己干活、能听指挥的 AI 玩家
- 让机器人陪玩：当护卫、农夫、矿工或搬运工
- 在允许机器人的服务器上观察自主游戏行为

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Minecraft-GPT is an autonomous AI companion for Minecraft Java Edition. It joins your server as a player and takes o
> L76: The model reads the bot's diary to plan each day. Once a game week it writes down what the bot has learned. When th
> L98: - OpenAI is the one AI provider (see AI model and providers).

## 星数曲线

```mermaid
xychart-beta
    title "TravnikovDev/Minecraft-GPT 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 16
    line [12, 14, 13, 15, 15]
```

2026-12-10 12 → 2026-12-31 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fb5b12b7c8e9` · [字段定义](../../DATASET.md)*
