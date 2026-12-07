# Abilityai/trinity

⭐ 834 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Abilityai/trinity) · [官网](https://www.ability.ai/trinity) · 组织维护

**自托管 AI Agent 运行平台：给 AI Native 公司部署、治理生产级 agent**

Trinity 是一个开源（Apache 2.0）自托管的 AI Agent 平台：将 Claude Code、OpenAI Codex、Gemini CLI 三种运行时上的持久化 agent 组织为部门、角色与汇报线，提供审批门（gated skills 与 Inbox）、git 形式的 agent 状态、append-only 审计日志、执行台账、成本限制与 kill switch；通过内置的 Cornelius 认知架构把运行产出沉淀为文件形式的知识。平台本身不含模型，需在部署后连接模型运行时；Enterprise 模块以可选子模块提供组织管理、SSO、RBAC、合规套件等。提供 Docker 一键安装脚本、git clone 部署、云市场镜像与 trinity-cli（pip）。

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

- 支持 Claude Code、OpenAI Codex、Gemini CLI 三种运行时，按聊天切换
- gated skills 审批门、Inbox 审批卡片、append-only 审计日志与 SHA-256 哈希链选项
- agent 状态以自有 git 仓库形式存在，支持 GitHub 同步与回滚
- channels 覆盖 Slack、Telegram、WhatsApp、语音电话、MCP、REST、CLI

## 适用场景

- 在公司自有基础设施上部署和运行多个生产级 AI agent
- 对不可逆操作设置人工审批门并留存审计记录
- 把 agent 的运行经验沉淀为团队可复用的知识文件

## 场景标签

`多智能体` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Persistent agents that keep their memory, share what they learn, and ship their own improvements - governed by rece
> L26: *Your coding agent writes the agent. Trinity runs it in production - with state, permissions and receipts.* It runs
> L122: Three runtimes - Claude Code, OpenAI Codex, Gemini CLI - and a model picker per chat. Each agent is its own contai

## 星数曲线

```mermaid
xychart-beta
    title "Abilityai/trinity 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 683 --> 847
    line [696, 750, 757, 761, 764, 767, 770, 775, 778, 782, 787, 791, 792, 794, 796, 801, 807, 813, 816, 817, 822, 825, 827, 828, 829, 834]
```

2026-11-07 696 → 2026-12-07 834（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `07f9591c022a` · [字段定义](../../DATASET.md)*
