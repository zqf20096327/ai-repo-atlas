# atliliw/langchainrust

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/atliliw/langchainrust) · [官网](https://atliliw.github.io/langchainrust/) · 个人维护 · 中文 README

**Rust agent 框架：提供崩溃安全工具执行与持久化运行**

由 25 个 crate 组成的纯 Rust 工作区，对外提供统一 facade：agent、工具调用、RAG/BM25/混合检索、LangGraph 风格图编排、MCP、A2A、guardrails 与评测。核心机制是崩溃安全的工具执行：副作用操作记录以 Prepared→InFlight→Succeeded/Failed/Unknown 状态机持久化，未确认结果不自动重试；0.35 起整个 run 成为可重放、分叉、对比的持久对象。默认构建不捆绑数据库依赖，多主机后端需自行实现接口。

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

- 崩溃安全工具执行：操作状态机持久化，write-before-side-effect 顺序
- 持久化 run：journal 支持重放、分叉、diff，无需再次调用模型
- Run→评测、反馈、经验库、回归冻结用例等 opt-in 模块
- lc-runtime 提供 /v1/runs HTTP 接口与只读 UI

## 适用场景

- 构建涉及外部副作用（支付等）且需崩溃恢复的 agent
- 长时间运行任务的暂停/续跑/交接与人工审批
- 对 agent 运行做回归冻结用例与失败变体对比
- 多 agent 编排（Supervisor/FanOut/Swarm/PlanExecute 等）

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Production-grade Rust agents with crash-safe tool execution.**
> L11: A 25-crate pure-Rust workspace with one public facade: agents, tools, RAG / BM25 / hybrid
> L40: framework's normal retry/timeout behavior. No proc macro is required for this

## 星数曲线

```mermaid
xychart-beta
    title "atliliw/langchainrust 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 22 --> 30
    line [23, 24, 25, 27, 28, 29, 29]
```

2026-12-02 23 → 2026-12-31 29（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a2bacb7f75bc` · [字段定义](../../DATASET.md)*
