# TravnikovDev/Minecraft-GPT

⭐ 13 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/TravnikovDev/Minecraft-GPT) · [官网](https://minecraft-gpt.com) · 个人维护

**Minecraft 里的自主 AI 玩家：自己玩全流程并接受主人聊天指令**

基于 Mineflayer 与 Bun/TypeScript 的 Minecraft Java Edition 机器人，以玩家身份加入服务器。无人指令时按里程碑自主游玩：木工具→挖矿→下界要塞获取烈焰棒，自行设计并建造房屋、修路、种田。主人聊天指令经模型解析为内置命令；所有动作由手写代码执行，模型仅选择动作，strict 工具参数用 Zod 校验。仅接入 OpenAI，设月度消费上限，超限后停止模型调用。需 Bun 1.3+、Minecraft Java 服务器（1.8–26.1）与 OpenAI API key。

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

- 自主游玩进度：从木工具到下界要塞取烈焰棒，可自行设计与建造建筑
- 模型只选命令、代码执行动作，工具参数经 strict 模式与 Zod 模式校验
- 月度消费上限 LLM_MONTHLY_CAP_USD，超限后不再调用模型
- 少量指令（stop/come/follow me 等）由代码直接响应，不经模型

## 适用场景

- 让 AI 机器人在自己服务器里自主生存游玩
- 聊天下达指令让机器人随行、守卫、种田、挖矿
- 观察 LLM 工具调用在长周期游戏任务中的运行方式

## 场景标签

 · 领域:游戏/AI Agent

## 证据(README 行号)

> L3: Minecraft-GPT is an autonomous AI companion for Minecraft Java Edition. The bot joins your server as a player, plays
> L36: Any other message goes to the model. The model picks one of the bot's commands and fills in its arguments. The comm
> L70: - OpenAI is the one AI provider (see AI model and providers).

## 星数曲线

```mermaid
xychart-beta
    title "TravnikovDev/Minecraft-GPT 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-26"]
    y-axis "stars" 11 --> 15
    line [12, 14, 13, 13]
```

2026-12-10 12 → 2026-12-26 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b6ef99b74bed` · [字段定义](../../DATASET.md)*
