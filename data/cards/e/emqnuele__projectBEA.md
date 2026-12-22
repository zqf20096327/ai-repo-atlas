# emqnuele/projectBEA

⭐ 36 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**跨 Discord/Telegram/Twitch/Minecraft 的常驻 AI 人格引擎**

一个 always-on 的 AI 人格引擎：同一心智同时接入 Discord（含语音通话）、Telegram、Twitch 和原版 Minecraft 服务器，而非每平台一个 bot。感知事件进入统一总线，由注意力门控按优先级决定是否回应以控制成本；记忆分日记、人物卡与自我 lore 三层，存在单个 SQLite 文件中，夜间运行整理进程。通过 FastAPI 后端加 React 前端的仪表盘管理，支持网页对话、语音、OBS 直播形象（图片/VRM 3D/Live2D）。默认本地模型运行无需 API key，也可配置 OpenRouter、OpenAI、Groq、Google AI Studio、Claude 获取更大模型；更新命令会备份并合并用户改写的人格文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一心智跨四个平台（Discord/Telegram/Twitch/Minecraft），Skill 插件化架构可运行时开关
- 三层记忆（日记/人物卡/自我 lore）存于单个可检查的 SQLite 文件，本地嵌入召回免 API 调用
- 注意力门控按优先级合并消息，一批一次推理周期以控制成本
- 默认本地模型运行无需 API key；支持 OBS 形象（PNG/VRM/Live2D）

## 适用场景

- 在 Discord 语音与文字中和一个有人格、记得你的 AI 陪伴对话
- 让 AI 以真实玩家身份进入 Minecraft 服务器与人互动
- 作为虚拟主播形象进行直播，实时说话并有 3D/Live2D 形象

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  An always-on AI persona across Discord, Telegram, Twitch and a vanilla
> L63: > No API key needed: she runs on local models, on your own machine
> L260: Every one of these is a **Skill**: a plugin that can perceive, expose tools,

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-03", "2026-12-16", "2026-12-22"]
    y-axis "stars" 30 --> 37
    line [31, 32, 34, 36, 36]
```

2026-11-23 31 → 2026-12-22 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0be2e689157f` · [字段定义](../../DATASET.md)*
