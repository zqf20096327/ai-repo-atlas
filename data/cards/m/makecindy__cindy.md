# makecindy/cindy

⭐ 10,804 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/makecindy/cindy) · [官网](https://cindy.app) · 组织维护 · 中文 README

**开源开箱即用的跨设备 AI Agent 桌面/移动客户端**

Cindy 是一个开源 AI Agent 客户端（pnpm monorepo，含 Electron 桌面端与 Expo/React Native 移动端），面向想在自有设备上运行 Agent 的用户。核心机制：多设备会话接续、跨设备共享模型提供方配置、手机端远程桌面控制电脑；将 Claude Code、Codex 与 Pi 三种 harness 收入统一界面并可切换，支持 Skills/插件/MCP 扩展、自动化例程与 Slack/Telegram 通道接入。客户端 Apache-2.0 免费且可 Skip Sign-In 本地运行；模型用量需已有订阅、API key、本地模型或官方托管服务，计费与限额由提供方决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多设备会话接续与跨设备模型提供方共享
- 统一接入 Claude Code / Codex / Pi 三种 agent harness
- Skills、插件与 MCP 扩展，SkillHub 分发
- 手机端内置远程桌面操作连接的电脑

## 适用场景

- 在手机和电脑之间接续同一个 Agent 会话与文件
- 把已有的 Claude Code/Codex 订阅接入统一客户端界面
- 通过手机远程桌面操作家里或公司的电脑
- 用多个 Agent 分工做规划、实现与评审

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L12: Cindy is an **open-source AI agent, ready out of the box and yours to shape**.
> L127: This repository contains Cindy's open-source **desktop and mobile clients** and
> L136: |`packages/*`|Shared client capabilities (auth, device-link, agent orchestration, model providers, …)|

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 3232 --> 11492
    line [7977, 8548, 8704, 8818, 8903, 3920, 9519, 9735, 9831, 9953, 10058, 10119, 10168, 10224, 10258, 10286, 10302, 10331, 10361, 10408, 10494, 10631, 10696, 10735, 10765, 10804, 10804]
```

2026-10-29 7,977 → 2026-12-01 10,804（+2,827）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `18c67cbd40a1` · [字段定义](../../DATASET.md)*
