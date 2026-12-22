# ethosagent/ethos

⭐ 24 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ethosagent/ethos) · [官网](https://ethosagent.ai) · 组织维护

**TypeScript AI agent 框架：以「专业人格」组织多智能体团队**

Ethos 是一个 TypeScript 编写的 agent 框架，核心理念是将人格（personality）作为架构而非提示词：默认提供 engineer、researcher、reviewer、debug 等 6 种专家人格，可自定义。同一人格可跨 CLI、Telegram、Discord、Slack、Email 运行，共享记忆与会话；多个人格可通过看板、共享文件、审计轨迹等可见工件协作。安装通过 npm 全局 CLI，生产环境提供 PM2 常驻方案，另有 macOS 桌面应用（未签名，需手动解除拦截）与 Docker 部署文档。文档列出 49 项安全保证与迁移工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种内置专家人格（engineer/researcher/reviewer/debug 等），可自定义
- 同一身份跨 CLI、Telegram、Discord、Slack、Email 多渠道运行
- 多人格团队通过看板、共享文件、审计轨迹等可见工件协调
- 发布 49 项具 file:line 引用的安全保证清单

## 适用场景

- 为代码、研究、审查等专项任务分别部署专家 agent
- 在 Telegram/Slack 等渠道接入绑定人格的机器人
- 在 VPS 或 Raspberry Pi 上用 PM2 常驻运行 agent 服务
- 将人格以 MCP server 形式暴露给桌面客户端

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: > **Ethos builds AI agents that have an identity — not a prompt.**
> L24: Each runs across CLI, Telegram, Discord, Slack, and Email — same identity, same memory, same boundary, every surfac

## 星数曲线

```mermaid
xychart-beta
    title "ethosagent/ethos 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-23 23 → 2026-12-22 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `070ca7c91118` · [字段定义](../../DATASET.md)*
