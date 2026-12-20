# itsfutsy/OmegaStar

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/itsfutsy/OmegaStar) · [官网](https://abramindustries.com/#omega-star) · 个人维护

**给个人用户的 Claude Code 加上 AI 员工组织与调度层**

Tauri 桌面应用，在用户已安装的 Claude Code（或 Codex）CLI 之上运行：按角色「雇佣」AI 员工，员工在用户登录下后台执行 claude -p，把对话纠正沉淀为可 diff、可撤销的 Agent Skills 格式技能，维护各自的例行日程，并通过组织图与真实同事的 Teams/Slack/邮箱/Jira 渠道协作。决策、提问与被拦截操作进入统一 Inbox 供批准；手机 App 通过扫码配对、端到端加密通知。需本机常开、无沙箱，状态为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用已安装的 Claude Code/Codex CLI 作为员工执行引擎，无需自建 agent 运行时
- 对话式教学沉淀为命名的、可 diff 与撤销的技能（开放 Agent Skills 格式）
- 组织图纳入真实同事，员工可经 Teams/Slack/邮件/Jira 主动联系
- Inbox 审批、监督模式、暂停日程等控制机制，后台默认并发上限 3 个任务

## 适用场景

- 把每周固定报告、邮件处理等重复工作交给 AI 员工定期完成
- 以角色模板雇佣员工并教其学会团队流程
- 在手机上批准员工提出的操作或重试失败的运行

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  AI agents you can trust to do real work on their own, with no agent know-how. Think who you'd hire and teach them l
> L22: By default, each AI employee runs Claude Code in the background (`claude -p`) under your login. After setup you can
> L91: 1. **Download and install** the app for your computer from the latest release:

## 星数曲线

```mermaid
xychart-beta
    title "itsfutsy/OmegaStar 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-20"]
    y-axis "stars" 8 --> 22
    line [9, 11, 15, 16, 19, 21, 21]
```

2026-11-21 9 → 2026-12-20 21（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `aa2c81a136e4` · [字段定义](../../DATASET.md)*
