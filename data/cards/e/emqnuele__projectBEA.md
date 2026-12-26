# emqnuele/projectBEA

⭐ 37 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**常驻 AI 人格引擎：跨 Discord/Telegram/Twitch/Minecraft 用同一个记忆陪伴交互**

以长驻进程运行单一角色（默认 Bea），把各平台输入汇为一条感知总线，由注意力机制按批次决定回应、工具调用或忽略。记忆层包含本地嵌入检索的日记、人物卡片与夜间自我巩固，全部存于单个 SQLite 文件。输出侧提供 10 种语音引擎与 10 种转录器（部分本地无 GPU 运行）、三种直播形象后端（PNG/VRM/VTube Studio），以及 FastAPI + React 的管理面板。支持脚本一键安装与带记忆合并的更新流程。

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

- 跨平台的单一感知总线与注意力批次调用，聊天繁忙时成本不随消息数线性增长
- 本地嵌入日记检索与夜间 self-lore 巩固，记忆无需 API 调用
- 10 种语音引擎/10 种转录器，含本地无 GPU 选项与语音混音工作台
- 技能插件系统：Discord/Telegram/Twitch/YouTube/Minecraft/屏幕观看/OBS 导演等按需开关

## 适用场景

- 在直播中运行一个能语音互动、控制 OBS 场景的 AI 虚拟主播
- 让 AI 角色作为普通玩家加入 Minecraft 原版服务器一起玩
- 在 Discord/Telegram 与一个跨平台共享记忆的 AI 伙伴长期聊天

## 场景标签

`聊天机器人` `语音合成` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  An always-on AI persona engine for Discord, Telegram, Twitch, YouTube and Minecraft.
> L23: ProjectBEA runs one character, Bea by default, as a long-lived process. It does
> L25: to do, and acts.

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 30 --> 38
    line [31, 32, 34, 36, 37, 37]
```

2026-11-27 31 → 2026-12-26 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c93e0a2dcaab` · [字段定义](../../DATASET.md)*
