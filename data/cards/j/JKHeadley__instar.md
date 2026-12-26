# JKHeadley/instar

⭐ 87 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/JKHeadley/instar) · [官网](https://instar.sh) · 个人维护

**个人持久 AI agent 运行时：调度、记忆与 Telegram 通道**

基于 Claude Code 或 Codex 进程构建的持久化个人 agent 服务器：以 cron 调度任务，用 SQLite+FTS5 存储跨会话记忆，通过 Coherence Gate 与安全门审查回复，内置崩溃恢复的 Lifeline 监督进程。用户经手机/桌面应用、Telegram、Slack、WhatsApp、iMessage 或仪表盘与之对话；会话为真实的 Claude Code/Codex 进程而非 API 封装。终端路径需 Node.js 22.13+ 与已登录订阅的 CLI，亦提供 Mac 应用免终端安装。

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

- 跨会话记忆（SQLite + FTS5，滚动摘要与上下文重注入）
- cron 任务调度、崩溃自动恢复与多机加密同步
- Telegram/Slack/WhatsApp/iMessage 多通道双向消息
- 支持 Codex CLI 跨框架切换（--framework codex-cli）

## 适用场景

- 让 agent 记住跨会话上下文并跟踪承诺
- 通过 Telegram 随时与自己的 agent 对话并接收审批请求
- 用 cron 定时任务让 agent 在无人值守时持续工作
- 在多台机器间共享同一 agent 与记忆

## 场景标签

`Agent 框架` `Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: Instar turns an AI you chat with into an agent that works with you over time. It remembers what you talked about la
> L64: Each session is a **real Claude Code or Codex process** with its native tools, sub-agents, hooks and skills. Not an
> L93: |**Job Scheduler**|Cron-based tasks with priority levels, model tiering, and quota awareness|→|

## 星数曲线

```mermaid
xychart-beta
    title "JKHeadley/instar 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-20", "2026-12-26"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-27 86 → 2026-12-26 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d8e3176b960c` · [字段定义](../../DATASET.md)*
