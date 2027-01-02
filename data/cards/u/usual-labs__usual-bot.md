# usual-labs/usual-bot

⭐ 25 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/usual-labs/usual-bot) · [官网](https://github.com/usual-labs/usual-bot/releases/latest) · 组织维护

**连接 Hermes 网关的 Mac/iPhone 客户端：与 Bots 聊天并审批命令**

面向运行 Hermes 网关的用户的开源消息客户端（macOS 用 Electron、iOS 用 React Native）：把 Hermes Bot Mode 里的每个 Bot 呈现为联系人，支持单聊、多 Bot 群聊（房间）、命令审批、语音通话、/goal 目标跟踪、/bg 后台任务、技能斜杠菜单、侧问 /btw、例行任务管理与推送通知。数据存于用户自建的 Hermes 网关，本地缓存近期会话支持离线查看。要求 Apple silicon Mac 或 iOS 26+ iPhone，声明独立于 Nous Research。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Bot 即联系人：单聊、多 Bot 房间群聊、@name 点名
- 内联审批 Bot 命令（一次/本聊天/总是/拒绝），秘密与 sudo 掩码输入
- 语音通话（设备端语音/网关语音服务）、听写、⌥Space 全局快捷消息
- 推送经网关 usual-bot 插件加密封发，应用关闭仍可收到

## 适用场景

- 在 Mac/iPhone 上与自托管 Hermes 网关的多个 Bot 对话
- 审批 Bot 想执行的命令并控制其运行方向
- 把多个 Bot 拉进房间同时提问
- 为 Bot 安排例行任务与后台任务并接收推送

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Usual Bot connects to the Hermes gateway you already run and works with Hermes
> L21: Bot Mode: each Bot is a contact
> L24: Bots are working and which need you. It also gets Hermes working: connecting, models and keys, updates,

## 星数曲线

```mermaid
xychart-beta
    title "usual-labs/usual-bot 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 26
    line [16, 17, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-04 16 → 2027-01-02 25（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1962f1c87a58` · [字段定义](../../DATASET.md)*
