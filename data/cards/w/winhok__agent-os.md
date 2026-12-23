# winhok/agent-os

⭐ 85 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/winhok/agent-os) · 个人维护 · 中文 README

**通过飞书编排 Claude Code 与 Codex 多智能体的自托管系统**

自托管的多智能体编排层：将 Claude Code 或 Codex CLI 会话绑定到飞书会话线程，支持按机器人角色（如负责人/产品/开发）分派任务、计划审批卡片、会话续接与上下文压缩、一次性/间隔/Cron 定时任务。任务在本机配置的项目目录执行，会话元数据、审批与运行记录留在本地。前置条件包括 Node.js 22.13+、已认证的 claude 或 codex CLI，以及带机器人能力的飞书自建应用。目前仅内置飞书这一 IM 传输通道。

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

- 线程级会话管理：续接、新建、恢复、压缩上下文、切换工作目录
- 双 CLI 引擎可选（Claude Code 或 Codex），按线程前缀 /codex /claude 指定
- 审批卡片与产品文档评审流程，文档评论可驱动修订
- 本地状态存储：会话、审批、定时任务与运行记录均在宿主机

## 适用场景

- 在飞书群里用自然语言给机器人分派编码任务并审批计划
- 多角色机器人协作：负责人分派、产品出方案、开发执行
- 定时让机器人汇总项目待办或执行周期性任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-hosted command layer for running Claude Code and Codex through Feishu (Lark).**
> L28: - **Two CLI engines:** Configure Claude Code or Codex as each bot's default engine, or choose one when starting a t
> L46: Feishu events, cards, and attachments are handled in `src/im/`. The session lifecycle, approval state machine, and 

## 星数曲线

```mermaid
xychart-beta
    title "winhok/agent-os 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 84 --> 96
    line [95, 90, 85, 85]
```

2026-12-12 95 → 2026-12-23 85（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `5324bc54b305` · [字段定义](../../DATASET.md)*
