# kaifaty/GothicAI

⭐ 31 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kaifaty/GothicAI) · [官网](https://kaifaty.github.io/GothicAI/) · 个人维护

**为《哥特王朝2》模组添加自由对话 AI NPC 与语音**

基于 OpenGothic 引擎的开源粉丝项目，为 Gothic II: Night of the Raven 提供自由对话、角色记忆与动态剧情：玩家可用自己的话语发言或打字，角色以各自语音回应；游戏记录事件，角色基于所见所闻形成信念，谎言会被证人拆穿；剧情导演根据原任务与玩家选择生成或改写任务。架构上 C++ 引擎运行世界模拟，Python AI 服务器经 WebSocket 与引擎交换事件，语言模型生成对话并提议动作，由引擎按游戏规则裁决。需要自备游戏正本，默认语音服务可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自由文本/语音输入对话，角色以各自语音回应并主动开启对话
- 每个角色基于亲历、被告知与听闻的信息形成信念与记忆
- 剧情导演根据任务依赖与玩家选择生成或调整任务
- C++ 引擎与 Python AI 服务器经 WebSocket 交换事件与动作请求

## 适用场景

- 用自己的话语与游戏 NPC 谈判交易或化解冲突
- 体验 NPC 记忆与谣言传播改变剧情走向的 RPG
- 基于其 Mod Kit 开发动作 RPG 模组或独立游戏

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Gothic AI is an open-source fan project that brings free-form conversation, character memory and a changing story to
> L33: The launcher starts the game and its local services. The engine and the Python AI server exchange world events and 
> L40: - **Build from source.** The build guide covers Windows, macOS and Linux, including how to check startup without a 

## 星数曲线

```mermaid
xychart-beta
    title "kaifaty/GothicAI 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 17 --> 32
    line [18, 21, 23, 25, 26, 27, 28, 29, 31, 31]
```

2026-12-01 18 → 2026-12-30 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `beb7d86e40a6` · [字段定义](../../DATASET.md)*
