# nerufuyo/nerubot

⭐ 36 · Rust · 推送 2026-12-25 · [GitHub](https://github.com/nerufuyo/nerubot) · 个人维护

**Rust 编写的 Discord 机器人：DeepSeek 聊天、管理与印尼语吐槽**

基于 Serenity/Axum/SQLx/Tokio 的 Discord 机器人，提供印尼语/英语聊天（按用户与服务器记忆最近 20 条消息）、10 条预置印尼语吐槽、踢人/封禁/超时/警告/清除等 moderation 并入库、服务器与成员统计、印尼节假日与斋月提醒、反应投票及小游戏命令。运行需 PostgreSQL 与 Redis，配置 Discord token 与 DeepSeek API key 后以 cargo 或 docker compose 启动；8082 端口提供提醒 dashboard、JSON API 与 Lark webhook 入口，需置于防火墙或带登录的代理之后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /chat 命令接入 DeepSeek 并保存每用户/服务器最近 20 条上下文
- moderation 命令（kick/ban/timeout/warn/purge）结果写入数据库
- 印尼节假日与斋月 sahoor/berbuka 时间提醒
- 8082 端口提供提醒 dashboard、JSON API 与 Lark 机器人 webhook

## 适用场景

- 在 Discord 服务器中提供可记忆上下文的聊天与吐槽互动
- 管理 Discord 服务器成员并留档 moderation 操作
- 统计服务器与成员活跃数据
- 推送印尼节假日与斋月时间提醒

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: There are ten of those in `src/commands/roast.rs`. When it isn't insulting your friends, NeruBot is a normal Discord
> L15: |`/chat`|It answers in Indonesian or English and remembers the last 20 messages per user and server|

## 星数曲线

```mermaid
xychart-beta
    title "nerufuyo/nerubot 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 35 --> 38
    line [37, 36, 36]
```

2026-12-03 37 → 2027-01-01 36（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bee9d9e5ca62` · [字段定义](../../DATASET.md)*
