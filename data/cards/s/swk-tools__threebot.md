# swk-tools/threebot

⭐ 179 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/swk-tools/threebot) · [官网](https://threebot.dev/) · 组织维护

**自托管的个人 AI agent 消息应用，运行在本地与已有订阅上**

Threebot 是一个自托管的个人 AI agent（Bot）消息应用，构建在开源编码代理运行器 T3 Code 之上。每个 Bot 以 T3 Code 线程形式存在，具备 Markdown 记忆与指令、后台运行、完成时通知等能力；支持英文自然语言定时例程、可实时查看并接管的浏览器操作、经 MCP 连接 GitHub/Linear/Notion/Gmail/Slack 等应用、多 Bot 房间、手机 Web 应用推送与审批。模型使用用户已有的 Claude/Codex/Gemini/Grok 等订阅或 Ollama 等本地模型。安全方面默认无沙箱、Bot 以本机用户身份执行，提供 Always Ask 列表与自动审查机制。macOS/Linux 一键脚本安装，Windows 提供安装包与 PowerShell 脚本，另支持 Docker 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Bot 是可随时在 T3 Code 中打开接管的真实线程
- 英文自然语言调度定时例程，空闲执行不消耗 token
- 通过 MCP 与目录连接 GitHub、Linear、Notion、Gmail、Slack 等应用
- iPhone/Android Web 应用提供推送、审批与远程浏览器控制

## 适用场景

- 在本机用已有 AI 订阅运行个人 agent 处理日常任务
- 定时执行如工作日 GitHub 摘要等自动化例程
- 通过手机远程审批和监控 agent 的执行
- 让 agent 自动操作浏览器完成登录类流程

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Personal AI agents that live as T3 Code threads, on your own machine and your own subscriptions.
> L23: Threebot is a self-hosted messaging app for personal AI agents called Bots. It runs locally on T3 Code, an open-sou
> L72: Every Bot is a real T3 Code thread you can open and take over in T3 Code anytime. Bots use any T3 Code provider (Cl

## 星数曲线

```mermaid
xychart-beta
    title "swk-tools/threebot 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 62 --> 184
    line [72, 73, 76, 79, 103, 109, 113, 116, 124, 131, 133, 141, 145, 147, 149, 151, 155, 158, 160, 163, 164, 168, 171, 174, 174]
```

2026-12-04 72 → 2027-01-02 174（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fd1536ef5880` · [字段定义](../../DATASET.md)*
