# Elflare/elbot

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Elflare/elbot) · [官网](https://elfreese.github.io/elbot-landing/) · 个人维护 · 中文 README

**给开发者的 Go 轻量 Agent/Chatbot 框架，省 token 且事件驱动**

以 Go 编写的轻量 Agent/Chatbot 框架，目标是压缩运行成本、上下文成本与维护复杂度。按需工具发现机制不在每轮注入全部工具 schema，仅暴露工具名由模型按需获取细节；提供 chat/work 双模式可分别配置模型、分层常驻与长期记忆（SQLite FTS 检索）、tool_weave Python 批量编排、Hook 扩展、标准与 LLM Cron、AgentSkill 技能系统，以及 Elnis 外部事件感知。支持 CLI、QQ OneBot、QQ Official、Telegram 平台，内置持久化 Session 与上下文压缩，带风险分级确认与 AST 级沙箱。项目仍在快速开发中，定位为个人使用的探索型框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按需工具发现（discover_tool）降低每轮 token 消耗
- chat/work 双模式可分别配置低成本与强能力模型
- Elnis 事件感知：系统告警、RSS、Webhook 等外部事件驱动
- Hook 系统插件可用任意语言编写，支持 CLI/QQ/Telegram 多平台

## 适用场景

- 搭建个人助手或平台 bot，控制上下文与 API 开销
- 用 LLM Cron 定时执行分析、汇总类任务
- 通过 Elnis 监听系统告警或 RSS 更新并由 Agent 处理

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: ElBot is a lightweight Agent/Chatbot framework written in Go, aiming to minimize operating costs, context costs, an
> L12: It supports general chat, tool calling, Hook extensions, long-term task scheduling, persistent Sessions, and contex

## 星数曲线

```mermaid
xychart-beta
    title "Elflare/elbot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c40cb4c67e32` · [字段定义](../../DATASET.md)*
