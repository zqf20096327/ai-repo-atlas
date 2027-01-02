# henomis/packtrail

⭐ 15 · Go · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/henomis/packtrail) · [官网](https://simonevellei.com/packtrail) · 个人维护

**仅依赖 NATS JetStream 的 Go 持久化工作流引擎**

以 NATS JetStream 为唯一基础设施的持久化工作流引擎，采用 workflow-as-data 模式：用 YAML 或 Go 结构体声明任务图（选择、fan-out/join、人工等待、动态映射、子流程、失败补偿路由），引擎解释执行。事件溯源：每次执行是有序事件日志，支持时间回溯、fork、重放与审计；定时器、cron、KV 与对象存储均由 NATS 提供，无需数据库或额外协调器。核心不含 agent/LLM 概念，任何语言可通过 JSON 协议编写 worker，附带 CLI 与调试 dashboard。需 Go 1.26+ 与 NATS 2.12+。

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

- 事件溯源日志，免费获得 time travel、fork、重放与审计
- 声明式任务图：choices、fan-out/join、human-in-the-loop、subflows、on_failure 补偿
- 任何语言编写 worker，仅需实现版本化 JSON 协议
- 仅依赖 NATS：durable timers、KV/object stores、副本复制，无数据库

## 适用场景

- 编排带人工审批节点的长时间业务流程
- 构建 agent 式工具循环等可持久化、可重放的智能体工作流
- 在仅有 NATS 的基础设施上运行分布式工作流，不引入额外数据库
- 需要失败补偿、故障注入测试与执行历史审计的后台任务系统

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A durable workflow engine built only on NATS JetStream.
> L20: - **Agnostic.** No agents, LLMs or tokens in the core. Budgets are generic
> L27: **What it is, and is not.** packtrail is a *workflow-as-data* engine: you

## 星数曲线

```mermaid
xychart-beta
    title "henomis/packtrail 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-25", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `2fb3a7be1dd2` · [字段定义](../../DATASET.md)*
