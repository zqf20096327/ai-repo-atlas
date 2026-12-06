# nikuscs/orbs

⭐ 58 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nikuscs/orbs) · 个人维护

**本地守护进程托管个人 AI 机器人，web/iOS/macOS 端对话**

Orbs 在用户自己的 Mac 上运行一个守护进程，每个机器人是一个持久的 Pi agent，拥有独立的会话、工具、技能与记忆，关闭应用后仍持续运行；设备通过本地网络或 Tailscale 与守护进程配对，无账号、无中间云服务。支持机器人互相对话（最深三层）、定时例程、文件附件、权限审批模式、加密存储的 API key 代理替换，以及文档/图表/HTML 工件页面。提供 macOS 应用、iOS 应用与 web 端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化 bot：会话跨重启保留，任务自行恢复
- 机器人间可互发消息并传递答案，支持子代理
- 权限模式（read-only/ask/auto/full）与加密 API key 本地代理
- 定时例程、工件构建与一键备份/恢复

## 适用场景

- 在自己电脑上长期运行多个私人 AI 机器人
- 通过 iPhone 或浏览器远程与家中 Mac 上的机器人对话
- 让机器人定时自动执行任务并汇总结果
- 给机器人配置 MCP 与技能，按权限模式控制工具调用

## 场景标签

`聊天机器人` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: Orbs runs a small daemon on your computer. Each bot is a persistent Pi agent with its own conversation, tools, skill
> L13: - 💬 **Persistent bots.** Give a bot a name, an avatar, instructions and a model. Its conversation survives restarts

## 星数曲线

```mermaid
xychart-beta
    title "nikuscs/orbs 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 45 --> 59
    line [46, 55, 56, 57, 58, 58]
```

2026-11-06 46 → 2026-12-06 58（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `533fcad78b19` · [字段定义](../../DATASET.md)*
