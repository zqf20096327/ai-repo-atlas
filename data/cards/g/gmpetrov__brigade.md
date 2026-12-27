# gmpetrov/brigade

⭐ 69 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gmpetrov/brigade) · [官网](https://www.brigade.lol) · 个人维护

**自托管的 AI 团队平台：用现有 Claude/ChatGPT 订阅运行 AI 队友**

开源（MIT）自托管平台，为用户组建多个 AI 队友，每个队友运行官方 Claude Code 或 Codex CLI 并以用户自己的账号登录，订阅额度内完成编码、客服回复、营销、销售跟进等任务。关键机制：多账号额度轮换（同一 provider 账号间续接任务）、触发器与定时例程自动启动线程、写入操作需人工审批的 Needs you 列表、密码存于 vault 不暴露给队友、每步操作留痕。本地运行免费，另提供每月 $99 的 Brigade Cloud 云端计算机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 队友运行官方 Claude Code/Codex CLI，用用户自己的订阅登录，不产生额外 AI 账单
- 同一 provider 多账号堆叠，额度用尽时任务中途切换
- 触发器/例程自动启动线程，写入类操作集中到一个审批列表
- 每个队友有独立浏览器、邮箱、Apps 权限与共享记忆库

## 适用场景

- 独自经营产品时让 AI 队友分担客服、营销和销售跟进
- 同时管理多个 agent 会话并统一跟踪哪个在等自己决策
- 复用已付费的 Claude Max 或 ChatGPT Pro 订阅而不买第二份 AI 服务
- 笔记本关机后把线程转移到云端计算机继续运行

## 场景标签

`多智能体` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Brigade is an open source, self-hosted alternative to Grok Bot.
> L24: Each teammate is the real **Claude Code** or **Codex**, signed in with your own account, with a job, its own
> L90:  🧑‍💻 The real Claude Code and Codex

## 星数曲线

```mermaid
xychart-beta
    title "gmpetrov/brigade 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-27"]
    y-axis "stars" 58 --> 70
    line [59, 60, 62, 61, 63, 65, 66, 67, 68, 69, 69]
```

2026-11-28 59 → 2026-12-27 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b4e49000d97b` · [字段定义](../../DATASET.md)*
