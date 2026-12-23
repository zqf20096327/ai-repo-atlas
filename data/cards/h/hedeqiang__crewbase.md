# hedeqiang/crewbase

⭐ 8 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hedeqiang/crewbase) · 个人维护 · 中文 README

**本地优先的多 Agent 工作台：可审计地协作完成任务**

在本地或服务器上运行一组 AI Agent 的工作台：每个 Agent 有独立工作区、模型与权限，在频道中交接工作并委派子 Agent，风险操作前弹出审批，所有行为写入本地只追加日志。安全机制包括三种运行模式（只读/沙箱/主机）、规则引擎、加密密钥库与哈希链审计日志。模型按任务类型路由并支持故障转移；Git 项目中每个写代码的子 Agent 使用独立 worktree，互相评审分支后才可合并。提供桌面应用（macOS/Windows/Linux）、Docker 服务端与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 Agent 频道协作：交接、子 Agent 委派、可视化工作流画布与共享任务看板
- 接入 Anthropic/OpenAI/Gemini/DeepSeek 等原生 provider 与任意 OpenAI 兼容端点，按任务路由并故障转移
- Git worktree 分支隔离与 Agent 互相评审、受限修复轮次的代码合入流程
- 三种运行模式与审批门控，密钥加密存储并从日志脱敏

## 适用场景

- 在本地或私有服务器上运行多个 Agent 协作处理开发与运维任务
- 通过审批卡和审计日志约束 Agent 的风险操作（推送、删除、支付）
- 让多个 Agent 并行改代码，经互评分支后安全合并
- 通过 Slack/Telegram/飞书/Lark 等渠道远程向 Agent 派活与审批

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local-first, model-agnostic workspace for a crew of AI agents.
> L19: Crewbase runs a team of agents on your own machine or server. Each agent has its own workspace, models and permissi
> L26: - **Any model.** Native Anthropic, OpenAI, Gemini, DeepSeek, xAI, Kimi, Zhipu, MiniMax, Qwen and Volcengine provide

## 星数曲线

```mermaid
xychart-beta
    title "hedeqiang/crewbase 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-17 8 → 2026-12-23 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bc37bcc5c800` · [字段定义](../../DATASET.md)*
