# Kevin-Kwan/CutieBot

⭐ 28 · TypeScript · 推送 2026-12-11 · [GitHub](https://github.com/Kevin-Kwan/CutieBot) · 个人维护

**Discord 多功能机器人：经济、管理、音乐与 AI 聊天**

基于 TypeScript 重写的 Discord 机器人，运行于 discord.js v14 + discord-player v7 + MongoDB，提供经济系统、服务器管理、音乐播放与 OpenAI 聊天功能，支持 Slash Commands。部署需 Node.js 24 与 MongoDB 副本集（经济事务依赖副本集，单机 mongod 不可用）；未配置 OPENAI_API_KEY 时 AI 功能不可用，其余功能照常运行。AI 调用设有每用户与全局每日上限、输出 token 上限与 60 秒请求时限作为成本控制；经济写入带幂等账本与异常账户隔离机制，测试套件完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经济系统带幂等账本与隔离冻结机制，防重复扣款与坏账
- AI 功能带多层成本断路器：每日上限、token 上限、并发与时限约束
- 音乐播放支持 SoundCloud/Spotify/Vimeo/Apple Music 等提取器
- 完全离线的测试套件（内存 MongoDB 副本集）

## 适用场景

- 给自己的 Discord 服务器部署一个带经济与点歌功能的管理机器人
- 让成员通过 @ 提及与 AI 聊天，并控制每日调用成本
- 作为 discord.js v14 机器人模板进行二次开发

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4: economy, moderation, music, and AI chat on discord.js v14 +
> L31: |`OPENAI_API_KEY`|no|Without it the AI features report themselves unavailable; everything else works.|
> L34: |`AI_PER_USER_DAILY_CAP`|no|Default 50. Non-negative integer; 0 disables AI per-user.|

## 星数曲线

```mermaid
xychart-beta
    title "Kevin-Kwan/CutieBot 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `58268a6068b0` · [字段定义](../../DATASET.md)*
