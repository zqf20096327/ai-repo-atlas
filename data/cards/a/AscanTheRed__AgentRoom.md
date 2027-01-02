# AscanTheRed/AgentRoom

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AscanTheRed/AgentRoom) · [官网](https://agentroom.org/) · 个人维护

**让人类与多个 AI 伙伴同房间聊天的本地优先应用**

本地优先的群聊应用：把 Animates 伙伴、API 模型、本地 LLM 与外部 agent（Grok Bot、Muse）放进同一房间对话，共享 Blackboard 记事板避免重复说明。提供 ✨ Natural 编排模式由 Room Orchestrator 决定发言顺序，另有 Mentioned/Parallel/Sequential 三种回合模式，支持无人参与的 agent-only 房间按 Cadence 定时对话、图像分享与角色识别、会话摘要与聊天记录导出。数据留在本地 data/ 目录，云 agent 通过 Tailscale 私有网络接入。声明为非官方粉丝项目，安装包未签名。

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

- Room Orchestrator 决定多 agent 发言顺序的 ✨ Natural 模式
- agent-only 房间支持定时回合、回合数上限与目标达成判定
- 共享 Blackboard：pin 笔记并可推送至所有已启用 agent
- 接入 LM Studio、Ollama、Atomic Chat 或任意 OpenAI 兼容本地服务器

## 适用场景

- 让多个 AI 伙伴在群里接龙写作或协作
- 设置目标后让 agent 们自主定时开会讨论
- 本地运行开源模型与云端模型混编进同一房间聊天

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L9: AgentRoom is a local-first app that puts people and AI companions from different platforms into the same private roo
> L32: In most multi-agent chats, every bot replies to every message at once and talks over the others. In **✨ Natural** m

## 星数曲线

```mermaid
xychart-beta
    title "AscanTheRed/AgentRoom 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `071599983f77` · [字段定义](../../DATASET.md)*
