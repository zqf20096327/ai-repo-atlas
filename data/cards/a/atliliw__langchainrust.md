# atliliw/langchainrust

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/atliliw/langchainrust) · [官网](https://atliliw.github.io/langchainrust/) · 个人维护 · 中文 README

**Rust 开发者的 agent 框架：带崩溃安全的工具执行**

25 个 crate 组成的纯 Rust 工作区，统一 facade 提供 agents、RAG/BM25/混合检索、LangGraph、MCP、A2A、guardrails 与评测。核心机制是崩溃安全的工具执行：操作状态以 Prepared→InFlight→Succeeded/Failed/Unknown 持久化，副作用前先写日志，未知结果不自动重试而交由操作者裁决；0.35 起整个 run 成为可重放、可分支的持久对象。提供 77 个可运行示例、中英文使用指南，默认构建无数据库依赖。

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

- 崩溃安全工具执行：副作用前持久化状态机，未知结果显式裁决
- 持久化 run journal：重放、分支、diff 均不需调用模型
- 20+ chat provider 统一 trait，含 OpenAI 兼容 base_url
- 检索支持 BM25 中英分词、RRF 混合、15+ 向量库后端

## 适用场景

- Rust 服务中调用有副作用的真实工具并需崩溃恢复
- 一个依赖内集成 agents、RAG、MCP/A2A 与评测
- 需要多进程本地持久化时启用 SQLite operation store

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: A 25-crate pure-Rust workspace with one public facade: agents, tools, RAG / BM25 / hybrid
> L196: |**Reliability**|Stable operation ids, memory/file operation stores, claim leases + heartbeat, invoke/stream check
> L258: - Teams that want agents, RAG, MCP/A2A, and evaluation behind **one dependency**

## 星数曲线

```mermaid
xychart-beta
    title "atliliw/langchainrust 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 27, 28, 28]
```

2026-11-25 22 → 2026-12-24 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `324a3f143950` · [字段定义](../../DATASET.md)*
