# h0ngcha0/grackle

⭐ 4 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/h0ngcha0/grackle) · 个人维护

**把个人 Grok Bot 接入 Slack 当独立队友运行的桥接器**

grackle 是一个 Node.js/Docker 网关：为每个已有 Grok Bot 创建独立 Slack 应用（专属 handle、头像、DM），通过 bot 的 webhook routine 转发消息与线程上下文，由 Grok Bot 自行回帖。支持 @mention、DM、listen 旁听群聊、bot 间互答、Socket Mode 免公网暴露、热更新 bots.json。前置条件是含 Grok Bot 的付费订阅、可建应用的 Slack 工作区与 Node 22.18+。回复经 routine 运行产生，延迟与用量受 Grok 平台限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bot 独立 Slack 应用，支持 @mention、DM、入频道邀请
- listen 模式旁听群聊并在安静 2 分钟后主动发言
- Socket Mode 运行，无需公网 URL、开放端口或 TLS
- bots.json 热更新，只重连被修改的 bot

## 适用场景

- 把已有的个人 Grok Bot 变成 Slack 工作区里的虚拟同事
- 让多个 bot 各自 persona 在频道与 DM 中协作回答
- 在树莓派/家用服务器上长期托管 bot 接入

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  Bring your personal Grok Bots into Slack as teammates.
> L12: grackle works with the Grok Bot you already have on a personal plan, through the bot's webhook
> L34: grackle listens to Slack for each bot. When someone mentions a bot or DMs it, grackle passes the

## 星数曲线

```mermaid
xychart-beta
    title "h0ngcha0/grackle 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `107df1a9bbcb` · [字段定义](../../DATASET.md)*
