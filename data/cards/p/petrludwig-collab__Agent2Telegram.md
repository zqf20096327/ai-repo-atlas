# petrludwig-collab/Agent2Telegram

⭐ 25 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/petrludwig-collab/Agent2Telegram) · 个人维护

**把编程 agent（Claude Code/Codex）接到 Telegram 的桥**

一个零依赖的 Python 桥接工具，通过长轮询 Telegram 收取用户消息，转交本机已安装的 agent CLI（Claude Code/Codex），并把回复送回聊天。支持文本、图片、文件与语音消息（语音转录需自备 ElevenLabs key）。安全机制为 Telegram 用户白名单；通过 tmux 托管 agent 会话，自动注册 Claude Code 的 Stop hook 以界定回合结束；支持多 bot 多会话、git 拉取式更新、cron 后台任务主动通知（notify 命令）与可选的 Agents Monitoring 健康监控。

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

- 核心仅用 Python 标准库，无 pip 依赖
- 长轮询架构无需公网 IP、webhook 或端口转发
- 用户白名单限制可驱动机器上 agent 的人
- 语音消息转录与语音回复（需 ElevenLabs key）

## 适用场景

- 在手机 Telegram 上远程驱动本机的编程 agent
- cron 任务或长构建结束后通过 bot 推送通知
- 一台机器为多个 tmux 会话各挂一个 agent bot

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: Agent2Telegram is a tiny, dependency‑free bridge. It long‑polls Telegram for messages from
> L173: The bridge shells out to these tools, so whatever they can do in your terminal, they can do

## 星数曲线

```mermaid
xychart-beta
    title "petrludwig-collab/Agent2Telegram 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-23 23 → 2026-12-22 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `36d0390d1030` · [字段定义](../../DATASET.md)*
