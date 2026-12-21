# getumbrel/murmur

⭐ 139 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/getumbrel/murmur) · 组织维护

**Hermes agent 的多端聊天客户端：浏览器/桌面/手机/IM 随处对话**

Murmur 是 Hermes Agent 的前端应用：以 React 移动端优先界面加小型 Node 服务器的形式，将 Hermes 的 profiles 与 sessions 呈现为带彩色形象的 Buddy 聊天。支持单聊、群聊（@点名）、流式输出、计划清单逐步展示、语音通话、WhatsApp/Telegram/Matrix 短信接入，以及与 Notion、Gmail 等应用的单点连接。提供 umbrelOS、macOS/Windows/Linux 桌面包、iPhone/Android 应用与 Docker 部署。依赖外部或内置的 Hermes Agent 0.22.7+ 实例，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多端同步：浏览器、macOS/Windows/Linux 桌面包、iPhone/Android、Docker 同一套聊天
- 消息通道接入 WhatsApp、Telegram 与 Matrix（端到端加密）
- 代理执行重要操作前以明文展示并等待用户确认
- 内置 Hermes 1.0.2，兼容 Hermes Agent 0.22.7 及以上

## 适用场景

- 在自己硬件上运行的个人 agent，从手机或桌面随时对话
- 把多个 agent 放进群聊协作完成任务
- 通过 WhatsApp/Telegram 短信联系家中 agent
- 配置 agent 每日定时简报并查看其记忆

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: Murmur is the app for Hermes Agent, the open-source agent that runs on your own hardware, remembers what matters, u
> L150: - **Hermes does the work.** Agents are Hermes profiles and chats are Hermes sessions. Murmur reads and writes the 

## 星数曲线

```mermaid
xychart-beta
    title "getumbrel/murmur 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 84 --> 144
    line [89, 90, 91, 94, 95, 97, 98, 99, 101, 103, 105, 108, 116, 118, 121, 124, 125, 127, 131, 132, 135, 139]
```

2026-11-22 89 → 2026-12-21 139（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7aeaab7ca671` · [字段定义](../../DATASET.md)*
