# ShenSeanChen/waku-agent

⭐ 2,522 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ShenSeanChen/waku-agent) · [官网](https://waku.one/gh) · 个人维护 · 中文 README

**本地可读源码的 AI agent 助手框架：loop/记忆/评测/常驻层**

本地优先的个人 AI 助手与 agent harness：约 95 行 Python 的循环、SQLite 单文件记忆（语义+情景+程序性，含是否记忆的 gate 与保留整理）、确定性测试与 LLM-as-judge 双轨评测及发布门，以及由事件收件箱、定时器、审批、发件箱组成的常驻层，事件先落盘可崩溃恢复。pip 安装或克隆源码，终端/仪表盘/Telegram/Discord 等网关接入；记忆可连接跨 agent 共享的 Waku Memory（个人免费，团队空间为托管服务）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 95 行纯 Python 的 agent loop，白板图与文件一一对应
- 单 SQLite 文件本地记忆：语义+情景+程序性，含记忆 gate 与整理 pass
- 内置评测：确定性测试与 LLM-as-judge 并列，带发布门与每轮 trace
- 常驻层：事件收件箱、定时器、人工审批（yes）、outbox，事件先落盘

## 适用场景

- 在笔记本上运行属于自己的本地优先个人助手
- 阅读可读源码学习 agent loop、记忆与评测的实现
- 让 agent 通过 Telegram/Slack 等常驻响应消息与定时任务
- 团队用共享记忆空间让多个 agent 读写同一份决策记录

## 场景标签

`Agent 框架` `AI 助手` `模型评测` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L8: serious agent: **Harness · Loop · Memory · Eval/LLM-Ops · Always-on**. No frameworks hiding the good parts.
> L118: **How is this different from ChatGPT or Claude Desktop?** Those are products you *use*. This is a
> L112: |**Harness**|gateways (terminal, dashboard, voice, Telegram, Discord, WhatsApp) and tools around one loop|architec

## 星数曲线

```mermaid
xychart-beta
    title "ShenSeanChen/waku-agent 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2263 --> 2545
    line [2286, 2290, 2295, 2300, 2336, 2363, 2376, 2385, 2395, 2407, 2415, 2429, 2433, 2434, 2435, 2438, 2443, 2446, 2464, 2479, 2492, 2500, 2507, 2509, 2516, 2518, 2522]
```

2026-11-27 2,286 → 2026-12-26 2,522（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9cb53a9546d1` · [字段定义](../../DATASET.md)*
