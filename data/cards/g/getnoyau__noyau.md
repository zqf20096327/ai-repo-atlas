# getnoyau/noyau

⭐ 33 · JavaScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/getnoyau/noyau) · [官网](https://getnoyau.com) · 组织维护

**自托管的多用户工作台：统一运行 25+ AI 编码 agent CLI**

自托管的多用户工作区，将 Claude Code、Codex、Gemini CLI 等 25+ AI agent CLI 汇聚在同一界面运行，提供跨引擎共享记忆（切换引擎保留上下文）、agent 间消息传递与任务委派、定时任务与带人工审批的工作流、手机端审批与远程访问。附带 Git worktree、PR diff 审查、Kanban、加密 vault、审计日志与 Linux 沙箱（bwrap+Landlock）。数据全部留在本地，零遥测。AGPL-3.0 许可，另有付费托管服务 Noyau Connect（未发布）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享记忆：在 Claude Code 与 Codex 等引擎间切换保留上下文
- 多 agent 协作：互相通信、委派任务、共享文件与项目知识
- 持久会话、定时任务、带人工审批的工作流与通知
- 自托管、多用户、OIDC SSO、Passkeys、零遥测

## 适用场景

- 在一台机器上集中运行和切换多个 AI 编码 agent CLI
- 团队多用户共享 agent 工作区并做权限与审计管理
- 从手机远程跟进和审批 agent 执行的任务
- 为 agent 配置 GitHub/GitLab/Jira 工作流与定时任务

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The self-hosted workspace for your AI agents.
> L6:  For developers, builders and teams — run 25+ AI agent CLIs on your machine with shared memory, GitLab/GitHub/Jira w
> L70: Noyau pairs a coding workspace with an orchestration layer:

## 星数曲线

```mermaid
xychart-beta
    title "getnoyau/noyau 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-07 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `528a1df1e586` · [字段定义](../../DATASET.md)*
