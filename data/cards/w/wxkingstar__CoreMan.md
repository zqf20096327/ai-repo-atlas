# wxkingstar/CoreMan

⭐ 20 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wxkingstar/CoreMan) · [官网](https://www.bilibili.com/video/BV1VcSYzxE7a/) · 个人维护 · 中文 README

**把 AI 编码助手接入飞书/企微的自托管团队多 Agent 协作平台**

用 Docker Compose 部署的管理端与装在用户机器上的 Runtime 守护进程组成：管理端负责消息收发、任务调度、权限与存储，Runtime 主动连回并在本机以隔离用户运行 Claude Code、Codex、OpenCode、Antigravity 等 CLI。按业务域组织 AI 员工与调度员，提供任务派单、群聊旁听、每日知识库沉淀、以提问人身份代理调用业务系统、写操作确认卡与审批、定时任务和用量审计。平台不提供模型额度，需自行登录各 CLI；企业微信目前仅支持基础聊天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调度 Claude Code / Codex / OpenCode / Antigravity 四种 CLI 底座，额度耗尽自动换席位、换机、换底座续跑
- 调用飞书与内部业务系统以提问人本人身份鉴权，写操作确认卡、批量写试跑、高风险走审批
- 调度员将群聊请求记成任务并分派，知识库每日从群对话、任务与规则文档自动编译
- 开发模式按会话建 worktree 改代码开 PR，支持跨模型 AI 员工做代码评审

## 适用场景

- 让研发、运营、数据、运维各有专职 AI 员工在群里接活并协作
- 登记告警机器人后让 AI 自动排查群内线上告警
- 内部业务系统通过平台代理安全地交给 AI 执行读写操作
- 为团队配置每日定时数据总结与多员工代码评审流程

## 场景标签

`多智能体` `编码 Agent` `代码审查` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L11: **自托管的团队多 Agent 协作与人机协作底座。**
> L13: 把 Claude Code、Codex、OpenCode、Antigravity 接入团队的飞书和企业微信，组织成各司其职的 AI 员工团队——它们在你们自己的机器上运行，通过统一的任务平台、调度员、组织知识库、按人鉴权的业务系统
> L53: - **CoreMan** 是用 Docker Compose 部署的管理端，负责收发聊天消息、排队调度、权限和数据存储。

## 星数曲线

```mermaid
xychart-beta
    title "wxkingstar/CoreMan 星数(近 9 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 21
    line [3, 4, 13, 15, 16, 17, 19, 20, 20]
```

2026-10-18 3 → 2026-12-28 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a7172903766` · [字段定义](../../DATASET.md)*
