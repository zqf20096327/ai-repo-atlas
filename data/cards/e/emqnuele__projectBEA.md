# emqnuele/projectBEA

⭐ 40 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/emqnuele/projectBEA) · [官网](https://projectbea.emqnuele.dev/) · 个人维护

**跨 Discord/Telegram/Twitch/Minecraft 的常驻 AI 人格引擎**

以单个长驻进程运行一个角色（默认 Bea）：各平台消息汇聚为统一感知流，经优先级注意力门控决定回应与否，LLM 按批调用而非逐条调用；记忆层含本地嵌入日记、人物卡片与夜间自省（self-lore），全部存于单个 SQLite 文件。输出端支持 10 种语音引擎与 11 种转录器（部分可本地运行、无需 GPU 与 key）、三种直播头像后端（PNG/VRM 3D/VTube Studio），以及通过 BeaCraft 客户端模组在原版服务器上以普通玩家身份行动的 Minecraft 技能。技能插件体系由所有者运行时开关，角色文件可随版本更新合并保留。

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

- 单一感知总线与注意力门控：每批感知一次模型调用
- 本地嵌入记忆（日记/人物卡/夜间自省）存于单个 SQLite 文件
- 10 种语音引擎 + 11 种转录器，其中 3 种语音、4 种转录可本地无 GPU 运行
- Minecraft 技能经 BeaCraft 模组在原版服务器模拟真实玩家

## 适用场景

- 打造跨多平台共享同一记忆的 AI 主播/虚拟主播
- 让 AI 以玩家身份加入原版 Minecraft 服务器与人互动
- 在 Discord/Telegram 社群里维护一个常驻人格角色
- 本地语音与转录方案驱动离线或无 key 环境

## 场景标签

`聊天机器人` `语音合成` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An always-on AI persona engine for Discord, Telegram, Twitch, YouTube and Minecraft.
> L37: - **Input.** Twitch and YouTube chat, Discord text and voice, Telegram, Minecraft events,
> L294: A **skill** is a plugin that can perceive, expose tools, add prompt rules and

## 星数曲线

```mermaid
xychart-beta
    title "emqnuele/projectBEA 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 41
    line [34, 36, 37, 38, 40, 40]
```

2026-12-04 34 → 2027-01-02 40（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6729f3fa2e08` · [字段定义](../../DATASET.md)*
