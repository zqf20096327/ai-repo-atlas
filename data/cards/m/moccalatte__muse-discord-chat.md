# moccalatte/muse-discord-chat

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/moccalatte/muse-discord-chat) · 个人维护

**把个人 Muse agent 接入 Discord 的线程式消息网关**

一个 Discord 网关程序：在频道中 @ 机器人即在会话线程中与自己已配置的 Muse 个人 agent 对话，支持 DM、文件收发、长答案附件化与消息突发合并。机制上采用无 webhook 的双半结构，通过 JSON 文件队列通信，机器人本身不调用 AI 模型，仅负责收发消息、用户白名单、出站密钥扫描与自愈（离线补收、断线重连、看门狗）。依赖用户已持有 Muse 账号，安装推荐由 Muse 自身按 SETUP.md 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人只做消息出入与安全边界，不调用 AI 模型
- 每会话一线程，标题由 Muse 设置一次，上下文跨线程镜像
- 出站密钥扫描与强制性用户白名单，无遥测
- 自愈机制：离线补收、每 10 分钟缺口扫描、看门狗重启

## 适用场景

- 在 Discord 里随时和自己的 Muse 个人 agent 对话
- 通过 Discord 传文件给 Muse 并接收报告附件
- 在 Muse 需要审批敏感操作时收到 Discord 通知

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L70: The bot is **ears and mouth only** — it never calls an AI model. It holds
> L72: Your Muse is the brain, woken on demand by a hook (5s poll) with a
> L148: - Only allowlisted humans can wake your Muse. This gateway is built for

## 星数曲线

```mermaid
xychart-beta
    title "moccalatte/muse-discord-chat 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `104a87cea891` · [字段定义](../../DATASET.md)*
