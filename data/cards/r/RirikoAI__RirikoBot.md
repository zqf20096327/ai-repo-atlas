# RirikoAI/RirikoBot

⭐ 58 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/RirikoAI/RirikoBot) · [官网](https://ririko.ai) · 组织维护

**自托管的多功能 Discord 机器人，含 AI 聊天与音乐等功能**

Ririko 是一个用户自行托管的多功能 Discord 机器人：播放音乐（经 Lavalink 4 支持 YouTube/Spotify/SoundCloud/Deezer）、AI 聊天与图像生成（Gemini、OpenAI 兼容 API、Ollama）、Waifu TCG 卡牌游戏、审核（警告/AutoMod/突袭警报）、经济与等级系统、抽奖小游戏，以及网页仪表盘供管理员在浏览器中管理服务器设置。2.0.0 为 TypeScript 全量重写，保留 1.x 全部命令的 slash 与 prefix 两种形式。自托管需同时运行 bot、dashboard、PostgreSQL 数据库与 Lavalink 音频服务，Docker 一条命令可启动全部四个组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 聊天与图像：接入 Gemini、OpenAI 兼容 API 与 Ollama，工具遵循 Discord 权限
- 音乐播放经 Lavalink 4 支持 YouTube/Spotify/SoundCloud/Deezer，带实时播放器消息
- 内置 Waifu TCG 卡牌游戏：卡牌掉落、交易、装备、地下城与季节 Boss
- npx ririko --docker 一条命令启动 bot、dashboard、PostgreSQL 与 Lavalink 四个组件

## 适用场景

- 在自己服务器上托管一个集音乐、AI 聊天、审核于一体的 Discord 机器人
- 给 Discord 社区添加经济、等级与卡牌收集玩法
- 管理员通过网页仪表盘免命令管理各服务器设置
- 在 Discord 中与 AI 对话并生成图像

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L13: Ririko is a multipurpose Discord bot you host yourself. It plays music, chats with AI, moderates your server, runs 
> L20: |AI chat and images|Gemini, OpenAI-compatible APIs and Ollama, with tools that respect Discord permissions.|

## 星数曲线

```mermaid
xychart-beta
    title "RirikoAI/RirikoBot 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-12-02", "2026-12-03"]
    y-axis "stars" 53 --> 59
    line [54, 57, 58, 58]
```

2026-10-31 54 → 2026-12-03 58（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e56db0f0e752` · [字段定义](../../DATASET.md)*
