# nikuscs/orbs

⭐ 57 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/nikuscs/orbs) · 个人维护

**在个人 Mac 上运行持久 bot 守护进程，多设备对话**

Orbs 在用户自己的 Mac 上运行守护进程，每个 bot 是一个持久的 Pi agent，拥有独立会话、工具、技能和记忆，关闭应用后继续运行。设备通过配对码经本地网络或 Tailscale 连接，无账号、无中间云服务。功能包括 bot 互相通信（最多三层）、可配置权限模式、API key 加密存储与本地代理替换、定时任务、artifacts 页面与备份命令。提供 macOS 应用（Apple silicon）、iOS 应用（TestFlight/EAS）和 Web 界面；工具以用户身份在本机运行，README 提示非沙箱环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bot 为持久 Pi agent，会话跨重启保留并自动恢复进行中的工作
- bot 可互相通信，最深三层，并可启动前台/后台子 agent
- 四种权限模式（read-only/ask/auto/full）与本地代理替换真实 API key 的密钥机制
- macOS 应用、iOS 应用与 Web 三种客户端，经 QR 配对连接守护进程

## 适用场景

- 在自己的 Mac 上运行常驻 AI bot，从手机或浏览器随时对话
- 让多个 bot 互相传递消息协作完成任务
- 定时让 bot 自动运行并查看结果
- 为 bot 配置技能与 MCP 服务器执行本机操作

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Your own bots, on your own Mac. Chat with them from the web, your iPhone or the desktop app.
> L5: Orbs runs a small daemon on your computer. Each bot is a persistent Pi agent with its own conversation, tools, skill
> L14: - 🔌 **Any model Pi can reach.** Log in to OpenAI Codex, Claude, Grok and other providers from Settings, or reuse th

## 星数曲线

```mermaid
xychart-beta
    title "nikuscs/orbs 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-28", "2026-12-02"]
    y-axis "stars" 45 --> 58
    line [50, 51, 52, 46, 55, 56, 57, 57]
```

2026-10-30 50 → 2026-12-02 57（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f2fac358ec00` · [字段定义](../../DATASET.md)*
