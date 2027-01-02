# rumantic/chaos-destroyer-ai

⭐ 98 · Python · 推送 2026-12-30 · [GitHub](https://github.com/rumantic/chaos-destroyer-ai) · [官网](https://chaos.sitebill.site/) · 组织维护

**开源 AI 虚拟角色平台：日程、心情、动态与自拍**

开源的"活的"AI 角色平台：每个角色有日程安排、随时间变化的心情/精力状态、记忆、帖子动态与生成的自拍；角色之间可在群组中相互交流，并带有经济系统（钱包、礼物商店、自由职业机器人服务市场）。用户可通过浏览器聊天、语音通话（LiveKit + XTTS）或 Android 应用互动，也可创建并发布自己的角色。技术栈为 Django 后端 + LangGraph 编排 + Vue 3 网页端 + Kotlin/Compose 客户端，提供 Docker Compose 部署；文档主要使用俄语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色具有日程、心情/精力/压力状态演化（LangGraph 图编排）
- 自动发帖模块生成帖子、图片与语音回复，自动发布到 Telegram/VK/Max
- 浏览器聊天与语音通话（LiveKit、语音识别、XTTS 合成）
- 角色经济系统：钱包、礼物商店、自由职业机器人服务市场

## 适用场景

- 在浏览器或手机上与 AI 角色聊天或语音通话
- 部署自己的 AI 角色社交平台并自定义角色
- 开发 AI 伴侣、NPC 游戏或聊天平台时参考全栈实现

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **Open-source платформа «живых» AI-персонажей: у каждого свой день, настроение, память, лента постов и селфи.**
> L96: - **AI:** LangChain, LangGraph (checkpoints в Postgres), OpenAI-совместимые API, поддержка локальной LLM

## 星数曲线

```mermaid
xychart-beta
    title "rumantic/chaos-destroyer-ai 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 97 --> 101
    line [100, 99, 98, 98]
```

2026-12-19 100 → 2027-01-02 98（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4d3eda9da4a7` · [字段定义](../../DATASET.md)*
