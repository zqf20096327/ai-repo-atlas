# mantou132/AgentDeck

⭐ 18 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mantou132/AgentDeck) · [官网](https://agentdeck.xianqiao.wang) · 个人维护 · 中文 README

**在手机上远程启动、操控与审批电脑上的 AI 编码 agent**

由手机 App 与桌面守护进程 agentdeckd 组成：在运行 agent 的电脑上安装守护进程，通过端到端加密的中继转发密文，手机端可切换 agent、启动会话、批准权限请求、语音对话、查看文件与 Git diff，并支持无人值守定时任务与防休眠。支持 Claude Code、Codex、Cursor 等 ACP 协议 agent，中继可自托管，提供 iOS/Android 应用与浏览器扩展。需要 Node.js 22+（npm 安装方式）。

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

- 手机端启动/操控/审批多种 ACP agent（Claude Code、Codex、Cursor 等）
- 端到端加密，中继仅转发密文，可自托管
- 推送通知、push-to-talk 语音与回复语音摘要
- 浏览文件、Git 变更与 diff，实时查看 agent 驱动的模拟器/浏览器画面

## 适用场景

- 离开电脑时用手机批准 agent 的权限请求并继续对话
- 在手机上查看 agent 修改的代码 diff 与运行画面
- 设置定时任务让 agent 在电脑上无人值守运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Your agents, in your pocket.** Run Claude Code, Codex, Cursor or any ACP agent on your own computer, and start, st
> L31: - **One app for every agent.** Claude Code, Codex, Cursor, GitHub Copilot, Google Antigravity, OpenCode, Qwen Code,
> L47: The phone app and your computer connect through a relay. Messages are end-to-end encrypted between the app and `age

## 星数曲线

```mermaid
xychart-beta
    title "mantou132/AgentDeck 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 15, 16, 17, 18, 18]
```

2026-12-03 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a5663ea50eea` · [字段定义](../../DATASET.md)*
