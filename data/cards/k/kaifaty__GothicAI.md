# kaifaty/GothicAI

⭐ 26 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kaifaty/GothicAI) · [官网](https://kaifaty.github.io/GothicAI/) · 组织维护

**为《哥特王朝2》提供 LLM 驱动 NPC 对话与语音的开源模组**

基于 OpenGothic 引擎的开源粉丝项目，为《哥特王朝2：夜鸦》加入自由对话、角色记忆与动态剧情：玩家可打字或语音输入，NPC 以各自声音回应并可主动交谈；每个角色基于所见所闻形成信念，剧情导演根据玩家选择生成或调整任务。架构上 C++ 引擎运行世界模拟，Python AI 服务器经 WebSocket 与引擎交换事件，语言模型生成对话并提议动作。需自备正版游戏，语音默认走可能产生费用的外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自由文本/语音输入的 NPC 对话，角色以各自声音回应并主动发起交谈
- 角色记忆系统：信念源于亲历、被告知或传闻，谎言可被目击者揭穿
- 剧情导演基于原任务与玩家选择生成新任务，存档回滚可恢复记忆状态
- Luau 脚本与数据文件的模组工具，可脱离 Gothic II 数据运行独立游戏

## 适用场景

- 用自然语言与 NPC 谈判交易、许诺或脱身，替代固定对话树
- 为 RPG 开发者提供带角色记忆与动态任务的引擎扩展参考
- 用 SDK 编写独立于原游戏的 RPG 世界与角色

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L9: **Conversations lead to action.** You can use the original dialogue choices or speak and type in your own words. Cha
> L33: The launcher starts the game and its local services. The engine and the Python AI server exchange world events and 

## 星数曲线

```mermaid
xychart-beta
    title "kaifaty/GothicAI 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 13 --> 27
    line [14, 15, 16, 17, 18, 21, 23, 25, 26, 26]
```

2026-11-20 14 → 2026-12-19 26（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `63bc4ec1238c` · [字段定义](../../DATASET.md)*
