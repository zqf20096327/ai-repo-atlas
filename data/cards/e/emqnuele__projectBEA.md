# emqnuele/projectBEA

⭐ 36 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**面向个人用户的跨平台常驻 AI 人格引擎，可陪聊、玩 Minecraft 并持久记忆**

以单个长驻进程运行一个角色（默认 Bea），将 Twitch、Discord 文本与语音、Telegram、Minecraft 事件和捐赠等统一为一条感知总线；注意力门按优先级分批调用模型，记忆用本地嵌入的日记、人物卡与夜间固化的自我设定存于单个 SQLite 文件。输出通过工具调用形式产生语音、消息与游戏动作。安装器自动获取 uv，默认 Companion 模式仅需一个 API key；更新走备份后合并流程以保留用户改写的人格文件。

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

- 多平台单一记忆：Discord/Telegram/Twitch/Minecraft 共享一个上下文窗口（默认 150k tokens）
- 本地嵌入记忆与夜间 Dream 固化，召回不消耗 API 调用
- Minecraft 通过 BeaCraft 客户端模组以普通玩家身份在原版服务器游玩，无需服务端改动
- 可插拔组件接口：LLM/TTS/STT/Avatar/Caption 各自支持多种实现

## 适用场景

- 在 Discord/Telegram 上有一个记得我的长期 AI 伙伴
- 让 AI 角色加入我的 Minecraft 服务器和其他玩家互动
- 直播时驱动带表情与口型的虚拟形象
- 本地部署一个不依赖云端的语音 AI 伴侣

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  An always-on AI persona engine for Discord, Telegram, Twitch and Minecraft.
> L23: ProjectBEA runs one character, Bea by default, as a long-lived process. It does
> L285: Every surface pushes onto one bus, the attention gate assigns priorities, and

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-03", "2026-12-16", "2026-12-23"]
    y-axis "stars" 30 --> 37
    line [31, 32, 34, 36, 36]
```

2026-11-24 31 → 2026-12-23 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7088e99cd6c3` · [字段定义](../../DATASET.md)*
