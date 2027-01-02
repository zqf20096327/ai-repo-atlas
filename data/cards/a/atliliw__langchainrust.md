# atliliw/langchainrust

⭐ 29 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/atliliw/langchainrust) · [官网](https://atliliw.github.io/langchainrust/) · 个人维护 · 中文 README

**Rust 语言的 LLM Agent 框架：提供崩溃安全的工具执行**

由 25 个 crate 组成的纯 Rust 工作区，提供单一公共门面：Agent、工具、RAG/BM25/混合检索、LangGraph、MCP、A2A、guardrails 与评测。核心机制是崩溃安全的工具执行：工具调用前先持久化状态（Prepared→InFlight→Succeeded/Failed/Unknown），进程重启后按 run_id 对账，未知结果不自动重试而交由操作者裁决；配合 RunJournal 将整次运行做成可重建、分支、对比的持久对象。以 Cargo crate 分发，要求使用方提供 Tokio 运行时；多主机后端未内置，需自行实现存储 trait。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 崩溃安全工具执行：副作用前写状态，重启后按 run_id 对账
- 持久化运行（RunJournal）：可 replay/fork/diff，多 Agent 运行记录为树
- 多 Agent 模式（Supervisor、GroupChat、Swarm、PlanExecute、ReWOO、LATS 等）接入同一持久化模型
- 评测/反馈/经验闭环：annotate_run、feedback、experience、回归冻结与跨进程重跑

## 适用场景

- 构建有外部副作用（如支付类）工具的 LLM Agent，需要中断后安全恢复
- 需要将 Agent 运行过程持久化并回放、分支、做回归对比
- 用纯 Rust 替代 Python 生态构建生产级多 Agent 系统
- 搭建带经验积累与撤销机制的长期运行 Agent 服务

## 场景标签

`Agent 框架` `多智能体` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Production-grade Rust agents with crash-safe tool execution.**
> L11: A 25-crate pure-Rust workspace with one public facade: agents, tools, RAG / BM25 / hybrid
> L87: 0.34.0 introduced an opt-in reliable path for tools with external side effects:
> L130: The framework cannot make an arbitrary external service exactly-once. The

## 星数曲线

```mermaid
xychart-beta
    title "atliliw/langchainrust 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 23 --> 30
    line [24, 25, 27, 28, 29, 29]
```

2026-12-04 24 → 2027-01-02 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c83fad1d66a4` · [字段定义](../../DATASET.md)*
