# Abilityai/trinity

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Abilityai/trinity) · [官网](https://www.ability.ai/trinity) · 组织维护

**自托管 AI Agent 平台：给 AI-native 公司持久化运行与治理智能体**

Trinity 以 Docker 自托管方式运行持久化 agent：每个 agent 是用户持有的 git 仓库，配备审计日志、执行台账与人工审批门（Inbox 卡片式 Approve/Discuss/Reject）。agent 组织为部门、角色与汇报线，目标绑定可量化指标；Cornelius 认知架构把运行经验沉淀为仓库内文件形成知识。支持 Claude Code、OpenAI Codex、Gemini CLI 三种运行时与按聊天切换模型，open core 模式下 Enterprise 以可选私有子模块提供 SSO、RBAC、合规套件等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以用户持有的 git 仓库存储，附 SHA-256 哈希链审计日志（可选项）
- gated skill 审批流：请求冻结后由指定审批人在 Inbox 处理
- 三种运行时（Claude Code/Codex/Gemini CLI）与按聊天的模型选择器
- 通过 Slack、Telegram、WhatsApp、电话、MCP、REST、CLI 等渠道交互

## 适用场景

- 在公司自有服务器上自托管一支可治理的 agent 团队
- 为不可逆操作配置人工审批门与成本限额
- 把 agent 运行经验沉淀为可迁移的团队知识库
- 通过审批卡与审计台账满足合规追溯需求

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Trinity is the operating system for the AI-native company - that you own.**
> L26: *Your coding agent writes the agent. Trinity runs it in production - with state, permissions and receipts.* It runs
> L119: Three runtimes - Claude Code, OpenAI Codex, Gemini CLI - and a model picker per chat. Each agent is its own contai

## 星数曲线

```mermaid
xychart-beta
    title "Abilityai/trinity 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 809 --> 911
    line [817, 822, 825, 827, 828, 829, 834, 839, 848, 850, 851, 854, 860, 869, 872, 876, 879, 881, 883, 887, 891, 894, 897, 900, 903, 903]
```

2026-12-01 817 → 2026-12-30 903（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2a2d56235c24` · [字段定义](../../DATASET.md)*
