# fengyiqicoder/onetag

⭐ 9 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/fengyiqicoder/onetag) · [官网](https://onetagai.com) · 个人维护

**把 Claude Code 会话接入 Telegram/Discord/Slack 群聊的 CLI**

OneTag 提供一个 npm CLI 与共享中继服务：用户在群组添加官方 bot 并获得连接码，在本机运行的 Claude Code 会话中执行 connect 命令后，群内任何人的提问经中继转发到本机后台进程，由该会话判断是否作答并回复；支持提及必答、mentions-only 模式、直聊连接与撤销码。中继以明文转发消息、不落盘日志，聊天历史仅存于本机 ~/.onetag。会话结束后需运行 stop，否则问题会被保存待下次 wait。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Telegram、Discord、Slack 三个平台接入运行中的 Claude Code 会话
- 无需 @ 机器人即可触发，会话自行判断消息是否针对它作答
- 中继明文转发但不在磁盘写日志，聊天历史仅存本机（每聊天最近 50 条）
- 提供可选 agent skill（npx skills add fengyiqicoder/onetag）

## 适用场景

- 让群里的同事直接向我的 AI 会话提问，省去复制粘贴
- 在团队 Telegram 群共享一个带项目上下文的会话
- 给远程协作者开放直聊入口并用 revoke 控制访问

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Add the bot to a Telegram group, a Discord channel or a Slack channel. People just ask, and the session on your mac
> L22: 2. Tell your Claude Code session to run `npx -y onetagai connect <code>`.
> L93: - **The CLI** on your machine (`onetag`) starts a small background process that polls the relay, keeps recent chat 

## 星数曲线

```mermaid
xychart-beta
    title "fengyiqicoder/onetag 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-12 5 → 2026-12-24 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ff90887207f0` · [字段定义](../../DATASET.md)*
