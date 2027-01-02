# uncooks/unc

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/uncooks/unc) · [官网](https://unc.sh) · 个人维护

**自托管编码 agent 编排平台：手机端遥控多 agent 协作开发**

自托管 agent 编排器，将 Claude Code、Codex、OpenCode 等 harness 的 agent 运行在本地或云端 VM 的 git worktree 中，用户从 web UI 或手机审批计划、回答问题、评审结果。核心机制：coordinator/worker/validator 角色分工、可自定义 workflow、跨 harness 共享的项目记忆（Markdown 记忆 + 三路检索 RRF 融合，bge-small 嵌入本地运行，无外部嵌入 API）、Slack/GitHub/GitLab/webhook 集成与事件 loop。当前处于 alpha 状态，web 应用与数据库至少需 2GB RAM 与 2 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 harness 共享项目记忆：Markdown 记忆 + 全文/语义三路检索与 RRF 融合，嵌入模型本地运行
- coordinator/worker/validator 角色与自定义 workflow、验证轮次配置
- 从 web UI 或手机/PWA 审批计划与评审 PR，Slack/GitHub/GitLab 内置
- loop 响应 Slack 提及、issue 评论、webhook 或定时事件

## 适用场景

- 用多个编码 agent 并行处理大型代码库任务并自动互检
- 通过手机审批 agent 计划和评审代码结果
- 团队共享项目记忆与 workflow 的自托管编码 agent 平台

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted agent orchestrator. Your agents work in a VM, you steer from your phone.
> L28: You hand unc a piece of work and pick a workflow for it. An agent or a team of agents runs it on your own machine o

## 星数曲线

```mermaid
xychart-beta
    title "uncooks/unc 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-16 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `708abec91b80` · [字段定义](../../DATASET.md)*
