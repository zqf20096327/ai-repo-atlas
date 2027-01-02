# jihadkhawaja/Egroo

⭐ 179 · C# · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/jihadkhawaja/Egroo) · 个人维护

**自托管端到端加密聊天平台，支持人与 AI agent 同聊**

自托管的聊天平台，提供文字消息、文件分享与语音通话。基于 .NET 10 / ASP.NET Core / SignalR 的 API 加 Avalonia 客户端，客户端覆盖 Windows、macOS、Linux、Android、iOS 与 Web。默认以 SQLite 存储，可切换 PostgreSQL。消息与附件使用设备密钥做端到端加密；支持频道语音通话（WebRTC）与同网段免账号的 Nearby 加密直连。AI 部分：可创建 AI agent，直接私聊、在频道 @ 提及或派发一次性任务，agent 可按频道分别保存与召回笔记（AgentSpace 笔记本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备密钥端到端加密消息与附件，待读载荷确认后删除
- Avalonia 客户端覆盖桌面、移动与 WebAssembly 六端
- AI agent 支持私聊、频道提及、一次性任务与按频道独立的笔记记忆
- WebRTC 频道语音通话与免服务器的 Nearby 加密直连

## 适用场景

- 自托管一套私有可控的聊天与语音平台
- 在频道里拉入自己的 AI agent 协助或执行任务
- 同一局域网内两台设备免账号加密传文本与语音

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Egroo is a self-hosted chat platform for text, file sharing, and voice calls. The Avalonia client runs on Windows, m
> L15: - Create AI agents, chat with them directly, mention them in channels, or assign one-time tasks.
> L16: - Let agents recall saved notes across sessions, with separate memory for each agent and channel.

## 星数曲线

```mermaid
xychart-beta
    title "jihadkhawaja/Egroo 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 178 --> 182
    line [180, 181, 179, 179]
```

2026-12-04 180 → 2027-01-02 179（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ada6d76c0216` · [字段定义](../../DATASET.md)*
