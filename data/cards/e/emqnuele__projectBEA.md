# emqnuele/projectBEA

⭐ 37 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**跨 Discord/Telegram/Twitch/Minecraft 的常驻 AI 人格引擎**

以常驻进程运行一个角色（默认 Bea），通过一个循环读取 Discord、Telegram、Twitch、Minecraft 等多个表面的输入，统一为感知总线并按优先级批量调用模型，输出语音、消息与游戏动作工具调用。记忆由本地嵌入的日记、人物卡与夜间自生成的 self-lore 组成，存于单个 SQLite 文件。提供 FastAPI 后端加 React 仪表盘（端口 8000），技能以插件形式由所有者运行时开关。安装器自动获取 uv 并运行设置向导，更新时对人格文件做合并备份。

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

- 单一循环与单一记忆跨多平台（Discord/Telegram/Twitch/Minecraft）
- 感知批量处理：每批调用一次模型并按优先级门控
- 本地嵌入日记回忆、人物卡与夜间 consolidation 记忆机制
- LLM/TTS/STT/Avatar 均位于抽象接口后，可换实现

## 适用场景

- 在 Discord/Telegram 与朋友长期聊天的陪伴角色
- 虚拟主播在 Twitch 直播中互动（PNG/VRM/VTube Studio 头像）
- 在原版 Minecraft 服务器上与其他玩家一起游玩的 AI 玩家

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  An always-on AI persona engine for Discord, Telegram, Twitch and Minecraft.
> L23: ProjectBEA runs one character, Bea by default, as a long-lived process. It does
> L285: Every surface pushes onto one bus, the attention gate assigns priorities, and

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 30 --> 38
    line [31, 32, 34, 36, 37, 37]
```

2026-11-26 31 → 2026-12-25 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5c62a402ffe0` · [字段定义](../../DATASET.md)*
