# atliliw/langchainrust

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/atliliw/langchainrust) · [官网](https://atliliw.github.io/langchainrust/) · 个人维护 · 中文 README

**纯 Rust 实现的 agent 框架：为开发者提供崩溃安全的工具执行**

由 25 个 crate 组成的纯 Rust workspace，通过单一 facade 提供 agent（函数调用、ReAct、Plan-Execute、多 agent 编排）、RAG/BM25/混合检索、LangGraph checkpoint、MCP 与 A2A 协议、guardrails 与评测。核心机制是崩溃安全的工具执行：操作 id 由 run_id/tool 名/tool-call id 派生，副作用前后持久化状态机，未知结果不自动重试，由操作者用 resolve_operation 处理。0.35 起整个 run 成为可回放、分支、diff 的 durable 对象；0.36 增加评测、反馈与经验管理。多主机后端不内置，需自行实现 trait。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 崩溃安全工具执行：状态持久化为 Prepared→InFlight→Succeeded/Failed/Unknown，未知结果不自动重试
- Durable runs：run 可回放（replay）、分支（fork）、对比（diff），无需再调用模型
- 检索模块含 BM25 中英分词、RRF/加权混合检索、15+ 向量库后端、GraphRAG/RAPTOR
- 协议支持 MCP（stdio/HTTP/OAuth 2.1）与 A2A v1.0.1

## 适用场景

- 为带外部副作用的工具调用（如支付）实现崩溃后可恢复的执行路径
- 构建多 agent 编排并记录完整运行日志以便审计
- 在 Rust 技术栈中搭建 RAG 检索与 agent 应用
- 对 agent 轨迹（工具调用与参数）做回归评测

## 场景标签

`Agent 框架` `多智能体` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L11: A 25-crate pure-Rust workspace with one public facade: agents, tools, RAG / BM25 / hybrid
> L242: |**Agents**|Function calling, ReAct, Plan-Execute, DeepResearch, Supervisor, GroupChat, subagents, handoffs, refle

## 星数曲线

```mermaid
xychart-beta
    title "atliliw/langchainrust 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 22 --> 29
    line [23, 24, 25, 27, 28, 28]
```

2026-11-27 23 → 2026-12-26 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `731ac2a1d78b` · [字段定义](../../DATASET.md)*
