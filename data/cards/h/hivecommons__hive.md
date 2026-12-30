# hivecommons/hive

⭐ 110 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/hivecommons/hive) · [官网](https://hive.hivecommons.dev/) · 组织维护

**AI coding agent 的仓库维护治理平台**

Hive 是面向维护代码仓库的 AI coding agent 的工作治理层：将 agent 接入共享任务队列、项目规则与评审记录，支持从 GitHub Issues/Projects、Linear、Jira 接入任务，覆盖 issue 处理、PR 修订与失败检查。提供权限治理（设置谁能查看、修改与合并，保留人工 hold 与分支规则）、任务认领防重复、预算与重试上限、对 agent 读取的外部文本做隐藏指令过滤，以及动作日志与评审记录的审计链。自带评审通过率、拦截测试等统计，并明确说明其统计局限。明确定位非模型网关或推理服务器，agent 与模型密钥由使用者自带。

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

- 将 agent 连接共享队列、项目规则与评审记录
- 权限治理与人工 hold、分支规则保留
- 对外部文本做隐藏指令（prompt injection）过滤
- 审计日志链接变更与评审、检查记录

## 适用场景

- 让多个 AI agent 与人协作处理 issue 和 PR
- 在开放 agent 维护仓库前设定权限边界
- 跟踪 agent PR 的评审修订与批准记录

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L21: Hive is the work-governance plane for AI coding agents that maintain repositories. It is not a model gateway or an 
> L103: An agent can write code. Hive connects agents to a shared queue, project rules and review records.

## 星数曲线

```mermaid
xychart-beta
    title "hivecommons/hive 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 93 --> 111
    line [94, 95, 96, 99, 100, 101, 102, 104, 105, 106, 107, 108, 109, 110, 110]
```

2026-12-01 94 → 2026-12-30 110（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a75cf8eff5b7` · [字段定义](../../DATASET.md)*
