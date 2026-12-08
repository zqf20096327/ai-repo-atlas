# PerryLink/dsh-github

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-github) · [官网](https://github.com/PerryLink/dsh-github-bot) · 个人维护 · 中文 README

**给 agent 接入 GitHub 操作的 DeepSeek Harness 插件**

面向 DeepSeek Harness 的社区插件，把 GitHub 的 PR、审查、issue 与 CI 接入 agent 回合：提供 15 个工具、4 族命令、后台审查 job 与 CI 复合动作。核心机制是写操作全部经 ctx.approval 人类审批（默认只注册 7 个读工具），token 逐操作从 credentials/环境变量/gh CLI 解析且不进日志。已迁移到 dsh-github-bot 仓库，旧 npm 包弃用，需 Node 运行于 DSH 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 15 个工具：7 读默认注册，8 写需 enableWriteTools 且经审批门
- 写操作 fail-closed 审批闸门，token 不落日志
- 后台 /review job 支持静态确定性分析或 model subagent 模式
- 随附 CI 复合动作、轮询审查机器人与状态检查门禁

## 适用场景

- 让 agent 在对话中创建、审查、合并 GitHub PR
- 为团队的 GitHub 写操作加人类审批流程
- 在 CI 中运行轮询式 AI 审查机器人与状态检查门禁

## 场景标签

`代码审查` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: 把 PR、审查、issue 与 CI 接入 DeepSeek Harness 的主机端插件：15 个工具、4 族命令、后台审查 job、CI 复合动作与状态检查门禁。
> L38: `dsh-github` 把 GitHub 的 PR、审查、issue 与 CI 接进 agent 的回合，同时给每个写操作套上审批笼子：`pr_create`、`pr_merge`、`review_post`、`issue_cl

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-github 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-08"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-08 28 → 2026-12-08 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6465d638c5e5` · [字段定义](../../DATASET.md)*
