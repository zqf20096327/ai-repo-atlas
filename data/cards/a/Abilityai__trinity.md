# Abilityai/trinity

⭐ 897 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Abilityai/trinity) · [官网](https://www.ability.ai/trinity) · 组织维护

**自托管 AI Agent 平台：为企业运行、编排并治理持久化 agent**

Trinity 是一个开源自托管的 agent 运行与编排平台：以 Claude Code、OpenAI Codex、Gemini CLI、OpenCode 为运行时，将 agent 按部门、角色与汇报线组织，支持定时任务、agent 互调、审批门控（gated skills + Inbox）、审计日志（可选 SHA-256 哈希链）与成本限额。每个 agent 是用户持有的 git 仓库，状态以容器隔离；Cornelius 机制将运行经验沉淀为仓库中的文件。通过 Docker 一键安装脚本、git clone 源码或云市场镜像部署；企业版以私有子模块提供 SSO、RBAC、合规套件等治理功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种以上运行时可切换：Claude Code、OpenAI Codex、Gemini CLI，另支持 OpenCode 对接 Ollama/OpenRouter/OpenAI 兼容端点
- 审批门控与护栏：不可关闭的 hooks、成本限额、循环预算、外呼 kill switch
- agent 状态 Git 原生：每个 agent 是可拉取、回滚的仓库，附 append-only 审计日志与执行台账
- OpenCore 结构：Apache 2.0 全平台开源，企业版私有子模块加 SSO/合规/凭证库

## 适用场景

- 在企业内网自托管运行一支可审计、可审批的 agent 舰队
- 让 coding agent 编写并部署生产环境中的业务 agent
- 为不可逆操作设置人工审批卡与护栏
- 通过 Slack/Telegram/WhatsApp/电话/MCP 多渠道接入同一批 agent

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Persistent agents that keep their memory, share what they learn, and ship their own improvements - governed by rece
> L120: Three runtimes - Claude Code, OpenAI Codex, Gemini CLI - and a model picker per chat. Each agent is its own contai
> L127: **One line, on a machine you control** (Docker and Docker Compose v2):

## 星数曲线

```mermaid
xychart-beta
    title "Abilityai/trinity 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 787 --> 903
    line [796, 801, 807, 813, 816, 817, 822, 825, 827, 828, 829, 834, 839, 848, 850, 851, 854, 860, 869, 872, 876, 879, 881, 883, 887, 891, 894]
```

2026-11-25 796 → 2026-12-24 894（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `70ff146bc5be` · [字段定义](../../DATASET.md)*
