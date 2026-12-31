# rumantic/chaos-destroyer-ai

⭐ 98 · Python · 推送 2026-12-30 · [GitHub](https://github.com/rumantic/chaos-destroyer-ai) · [官网](https://chaos.sitebill.site/) · 个人维护

**开源『活体』AI 角色平台：日程、心情、动态与自拍**

由游戏化训练器演化而来的全栈 AI 角色平台：每个角色拥有日程、情绪状态、记忆、帖子流与按日程生成的自拍，角色之间可在群组中相互交流，并带有钱包、礼物商店与自由职业机器人服务市场的经济系统，用户可创建并发布自己的角色。后端 Django + Celery + PostgreSQL，AI 层用 LangChain/LangGraph（checkpoint 存 Postgres），支持 OpenAI 兼容 API 与本地 LLM；平台可自动向 Telegram、VK、Max 发布帖子。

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

- Day Orchestrator 用 LangGraph 生成角色日程与状态演化
- 支持本地 LLM 与 OpenAI 兼容 API 生成帖文与图片
- Matrix Synapse + appservice 桥接的聊天与 Centrifugo 实时消息
- Android（Kotlin/Compose）、Vue 3 Web 客户端与可嵌入聊天 widget

## 适用场景

- 搭建有人设与日程的 AI 虚拟角色社区
- 让平台自动运营社交频道内容发布
- 研究 LangGraph 驱动的自主角色/自由职业机器人实现
- 为外部站点嵌入 AI 聊天 widget

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **Open-source платформа «живых» AI-персонажей: у каждого свой день, настроение, память, лента постов и селфи.**
> L57: |**Day Orchestrator**|Генерирует день персонажа: расписание, активности, ограничения, эволюция состояния (граф на L
> L82: - **AI:** LangChain, LangGraph (checkpoints в Postgres), OpenAI-совместимые API, поддержка локальной LLM

## 星数曲线

```mermaid
xychart-beta
    title "rumantic/chaos-destroyer-ai 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 97 --> 101
    line [100, 99, 98, 98]
```

2026-12-19 100 → 2026-12-31 98（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `11b03658b497` · [字段定义](../../DATASET.md)*
