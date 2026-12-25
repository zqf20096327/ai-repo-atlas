# LofiSu/LofiBot

⭐ 178 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LofiSu/LofiBot) · [官网](lofisu.github.io/LofiBot) · 个人维护 · 中文 README

**本地运行的个人 AI agent：跨会话记忆、定时任务与桌面客户端**

以 TypeScript 运行时的个人 AI agent，本地运行：Router 接收消息并分派给后台 Workers，各 Worker 在独立异步 ReAct 会话中执行任务并经 Outbox 返回回复；状态存储于 SQLite，提供跨会话的转录、笔记与主题页记忆，发布新记忆版本前校验来源证据；常驻 daemon 处理定时例程与频道事件，Watchdog 检测停滞任务。支持沙箱工具、可选 MCP 服务器、本地专家 agent 与所有者审批流。面向想要本地个人助理的个人用户，附 Rust 原生桌面客户端与 CLI。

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

- 跨会话记忆：作用域转录、可编辑笔记与主题页，发布前校验来源证据
- Router/Workers 异步 ReAct 架构与持久 Outbox 回复投递
- 常驻 daemon 定时例程与 Watchdog 停滞检测
- 沙箱工具、可选 MCP 服务器与所有者审批流

## 适用场景

- 在本地运行一个能记住上下文的个人 AI 助理
- 安排定时例程与频道消息的自动化处理
- 通过桌面客户端、CLI、Feishu/iMessage 等渠道与 agent 交互

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: LofiBot is a personal AI agent that runs locally. It remembers context across sessions, handles scheduled work, and 
> L11: - **Conversation and execution:** the Router receives messages and assigns work. Workers run tasks in separate asyn

## 星数曲线

```mermaid
xychart-beta
    title "LofiSu/LofiBot 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 161 --> 179
    line [162, 166, 168, 169, 170, 171, 173, 175, 176, 175, 177, 178, 178]
```

2026-11-29 162 → 2026-12-25 178（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `adee7f5d6b98` · [字段定义](../../DATASET.md)*
