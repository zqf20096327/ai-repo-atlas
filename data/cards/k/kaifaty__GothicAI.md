# kaifaty/GothicAI

⭐ 32 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kaifaty/GothicAI) · [官网](https://kaifaty.github.io/GothicAI/) · 组织维护

**为《哥特王朝2：黑夜乌鸦》提供 AI 对话 NPC 与语音交流的模组**

开源粉丝项目，在 Jivat Engine（基于 OpenGothic）上为 Gothic II 增加自由对话、角色记忆与动态剧情：玩家可说话或打字以自己的措辞交流，NPC 用各自声音回复并发起对话；每个角色从目睹、被告知与传闻中形成信念，谎言会被目击者戳穿；剧情导演基于原任务与玩家选择生成新任务或改编任务。架构上 C++ 引擎与 Python AI 服务通过 WebSocket 交换事件，语言模型生成对话并提议动作，由引擎按游戏规则裁决。需要玩家自备 Gothic II Gold 正版，语音默认走外部付费服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自由语音/文字对话，NPC 独立发声并主动加入讨论
- 角色信念与记忆系统：谎言可被目击者推翻，消息在镇内传播
- 剧情导演基于原任务、玩家选择动态生成或改编任务
- C++ 引擎与 Python AI 服务经 WebSocket 协作，记忆随存档回滚

## 适用场景

- 玩 Gothic II 时体验由 LLM 驱动的自由 NPC 对话
- 通过谈判、承诺、约定会面等方式用对话解决冲突
- 在引擎上开发带 AI 角色的独立 RPG 模组或游戏

## 场景标签

`聊天机器人` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Gothic AI is an open-source fan project that brings free-form conversation, character memory and a changing story to
> L33: The launcher starts the game and its local services. The engine and the Python AI server exchange world events and 
> L39: - **Play Gothic II.** You need your own copy of Gothic II Gold with Night of the Raven. The current source supports

## 星数曲线

```mermaid
xychart-beta
    title "kaifaty/GothicAI 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 33
    line [23, 25, 26, 27, 28, 29, 31, 32, 32]
```

2026-12-04 23 → 2027-01-02 32（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8be4192ae3f6` · [字段定义](../../DATASET.md)*
