# emqnuele/projectBEA

⭐ 34 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**跨 Discord/Telegram/Twitch/Minecraft 的持久人格 AI 代理引擎**

一个常驻运行的 AI 人格引擎：单一心智接入 Discord 语音/文字、Telegram、Twitch 聊天与原版 Minecraft 服务器。机制上包含注意力门（按优先级批量合并消息、控制推理成本）、三层记忆（日记、人物卡、夜间固化的自我认知，存于单个 SQLite 文件）、150k 默认滑窗上下文，以及可开关的 Skill 插件体系。默认以本地模型运行、无需 API key，提供 FastAPI 后端与 React 前端仪表盘、VRM/Live2D 形象推流、流式语音输出；通过 install.sh/ps 或 uv 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注意力门：按优先级批量合并消息，每批一次推理周期
- SQLite 三层记忆：日记、人物卡、夜间 self-lore 固化
- 通过 BeaCraft Fabric 客户端 mod 在原版服务器上扮演真实玩家
- 支持 PNG/VRM/VTube Studio 三种推流形象与口型同步

## 适用场景

- 搭建跨平台常驻 AI 主播/虚拟形象，与观众实时互动
- 让 AI 以玩家身份加入 Minecraft 服务器一起游玩
- 运行有长期记忆、可跨会话记住用户的私人陪伴 AI
- 低成本接入 Twitch 高频聊天室，只回应重点消息

## 场景标签

`Agent 框架` `Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7:  An always-on AI persona across Discord, Telegram, Twitch and a vanilla
> L8:  Minecraft server. The same mind in all of them, not a bot per platform.
> L27: **She perceives.** Twitch chat, a voice in a Discord call, a death in Minecraft,
> L99: Three layers, all of them in one SQLite file you can open, inspect, back up or

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-28", "2026-12-03", "2026-12-11"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 34, 34]
```

2026-11-12 29 → 2026-12-11 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7d0a279474dc` · [字段定义](../../DATASET.md)*
