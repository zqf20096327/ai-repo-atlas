# PHOENIX-collab-bot/Una

⭐ 4 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/PHOENIX-collab-bot/Una) · [官网](https://myuna.ggff.net/) · 个人维护 · 中文 README

**给 QQ/Telegram 用户提供 24/7 双人格 AI 陪伴机器人**

单个约 65MB 内存的 Python 进程运行两个互补人格的陪伴机器人：Una 接入 QQ 官方 C2C，Eva 接入 Telegram 私聊。记忆层使用 SQLite FTS5 实现双库物理隔离的混合 RAG，支持姐妹日记只读互看；聊天、视觉与语音转写共用一个 OpenAI 兼容 API key；内置 AI 资讯雷达、GitHub 趋势获取、辩论剧场命令与 Web 控制台。提供 install.sh、Docker Compose 与 AI Agent 引导三种部署路径，运行内存约 65MB，可在 2 核 1GB VPS 上长期运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 双库物理隔离 RAG，含 CJK 2/3-gram 分词与联想 tags
- 一个 LLM_API_KEY 同时驱动聊天、视觉与 DeepSeek ASR 语音转写
-  Sisters 日记只读互看（peek_sister_diary）与 /council 双人辩论剧场
- 零 key 聚合 Hacker News/Hugging Face/GitHub 的 AI 资讯雷达

## 适用场景

- 在低配 VPS 上自托管长期记忆的 AI 聊天陪伴
- 同时给 QQ 和 Telegram 提供不同人格的助手
- 每天定时推送 AI 资讯早报与趋势巡逻
- 用 /roast、/whip 做吐槽式监督与反拖延打卡

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17:  One ~65MB Python process. Two twin AI souls with physically isolated diaries—and polar-opposite temperaments.
> L29: > **Una × Eva** takes the opposite path: running 24/7 on the cheapest **2-core 1GB Linux VPS** in a single async Py
> L55: - **Single-Key Multimodal Perception (Vision + Voice ASR + Channel Forwards)**:

## 星数曲线

```mermaid
xychart-beta
    title "PHOENIX-collab-bot/Una 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4f4f614c7f6b` · [字段定义](../../DATASET.md)*
