# dendrux/dendrux

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dendrux/dendrux) · 个人维护

**可暂停/恢复并持久化证据的 Python 异步 Agent 运行库**

面向需要在流程中等待人工审批、用户输入或客户端工具结果的 Agent 场景：运行状态持久化到数据库（SQLite/PostgreSQL/MySQL/MariaDB），可按 run id 在任意进程中恢复；提供审批门控、客户端工具、子代理、取消/重试/幂等、sweep/reclaim 恢复、工具策略与预算控制、PII 脱敏与多租户，以及 RunStore 读取接口与 OpenTelemetry 可观测性。以 Python 库形式提供，不托管平台、不启动后台 worker，服务器、路由与扩缩由用户自建。要求 Python 3.11+。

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

- run 暂停后全量状态入库，可跨进程按 id 恢复
- 审批门控与客户端工具（浏览器/表格/桌面端回传结果）
- sweep()/reclaim() 手动触发的停机恢复与声明围栏
- 工具策略、token/费用预算、PII 脱敏与默认严格多租户

## 适用场景

- 退款等需要人工审批的操作流中暂停并恢复 agent 运行
- 工具需在用户浏览器或桌面端执行的服务端 agent 编排
- 需要将 agent 运行历史作为证据持久化并回查的审计场景

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Python library for agent runs that pause for people, approvals and client-side tools, and resume in any process b
> L107: ## Providers and databases
> L151: ## What Dendrux is not

## 星数曲线

```mermaid
xychart-beta
    title "dendrux/dendrux 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `27cc64a8625b` · [字段定义](../../DATASET.md)*
