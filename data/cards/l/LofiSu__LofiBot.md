# LofiSu/LofiBot

⭐ 175 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/LofiSu/LofiBot) · [官网](lofisu.github.io/LofiBot) · 个人维护 · 中文 README

**本地运行的个人 AI 代理：跨会话记忆、定时任务与原生桌面端**

以本地运行为核心的个人 AI 代理：TypeScript 运行时由 Router 分派消息给后台 Workers，各任务在独立异步 ReAct 会话中执行，状态存于 SQLite，回复经 Outbox 投递到桌面端、CLI 及已接入渠道（Feishu、iMessage、GitHub、A2A）。常驻 daemon 处理例行任务与渠道事件，Watchdog 监测停滞任务；记忆系统保存会话转录、可编辑笔记与主题页，发布新记忆版本前核查来源证据；工具在沙箱中运行，支持可选 MCP 服务器、本地专家代理与所有者审批流；可选 OpenTelemetry 在本地 Phoenix 收集器记录模型与工具调用。要求 Node.js 22.15+、pnpm 与 OpenAI 兼容模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Router/Workers 架构：后台 ReAct 会话执行任务，Outbox 统一投递回复
- 跨会话记忆：转录、笔记、主题页，发布新版本前核查来源证据
- 常驻 daemon 定时任务与渠道事件，Watchdog 检测停滞任务
- Rust/Rune 原生桌面客户端，支持流式回复、任务审批与项目终端

## 适用场景

- 在本地保存一个能记住上下文的个人助手
- 让代理按计划处理例行工作和渠道消息
- 接入 Feishu、iMessage、GitHub 等渠道收发代理回复
- 通过 MCP 服务器与专家代理扩展任务能力

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: LofiBot is a personal AI agent that runs locally. It remembers context across sessions, handles scheduled work, and 
> L11: - **Conversation and execution:** the Router receives messages and assigns work. Workers run tasks in separate asyn

## 星数曲线

```mermaid
xychart-beta
    title "LofiSu/LofiBot 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 161 --> 176
    line [162, 166, 168, 169, 170, 171, 173, 175]
```

2026-11-29 162 → 2026-12-17 175（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ec38acf5475b` · [字段定义](../../DATASET.md)*
