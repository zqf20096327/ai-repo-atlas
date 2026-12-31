# division-sh/swarm

⭐ 26 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/division-sh/swarm) · [官网](https://www.division.sh) · 组织维护

**运行自主多智能体系统的确定性编排平台**

以单个 Go 二进制交付的运行时：用户在 YAML 中声明实体状态机、订阅与 agent，确定性引擎负责调度、隔离、计费、持久化与崩溃后恢复，路由由 CEL 条件驱动而不由 LLM 决定，任何运行可从事件日志重放或分叉。人类审批作为一等事件参与流程。默认本地 SQLite，生产可选 Postgres；spec 驱动并附带 200+ 一致性校验包，适合让 LLM 辅助编写 flow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实体状态机 + CEL 确定性路由，LLM 不控制系统流
- 每次状态变更为原子事务，运行全程可重放、可分叉、可审计
- 每实体 Docker 工作区实现文件与进程级 agent 隔离
- 内置 Anthropic API、Claude CLI、OpenAI 兼容端点与无凭证 Python mock 运行时

## 适用场景

- 把工单、订单类业务建模为多 agent 协作的状态机流程
- 需要崩溃恢复与全程审计的长周期 agent 任务
- 通过分叉历史运行对比不同策略或修正后的结果

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Swarm runs fleets of LLM agents as a durable, stateful system. You declare it in YAML and a deterministic engine ru
> L16: More than a simple orchestrator that decides which agent runs next, Swarm runs the system around it. Work is modele
> L27: - **The control loop is deterministic.** No LLM decides what fires next. Routing is derived from declared subscript

## 星数曲线

```mermaid
xychart-beta
    title "division-sh/swarm 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-02 25 → 2026-12-31 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6c4b75508158` · [字段定义](../../DATASET.md)*
