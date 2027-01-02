# National-Compute/allen

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/National-Compute/allen) · [官网](https://nationalcompute.io) · 组织维护

**Rust agent 运行时与 SDK：策略护栏、精确花费上限、崩溃恢复**

由 National Compute 开发的 Rust agent 运行时与 SDK，包含 11 个 crate，按 Layer 0–4 分层：纯策略核心、SQLite 持久化与原子 StepCommit、五种方言（Anthropic/OpenAI/Google 等）的 SSE 流式传输、单属主 Tokio actor 运行时与高层 builder SDK。关键机制包括编译式状态机护栏、七角色权限分离矩阵、MicroUsd 整数花费记账、崩溃后 fail-closed 恢复，以及 SSRF 防护与后量子混合 TLS。以 crates.io crate 形式分发，需 Rust 1.94+。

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

- 原子 StepCommit 与 OwnerFence 租约实现崩溃后 fail-closed 恢复
- 7 角色 ExecutionRole 矩阵与可收窄的 PolicyCeiling 权限模型
- MicroUsd 精确整数花费记账与 BudgetLimits 支出上限
- 五种 LLM 协议方言流式传输，支持 wasm32 编译的策略核心

## 适用场景

- 为自托管 Rust 服务构建带审批钩子和预算约束的 agent
- 需要崩溃恢复与防重复执行副作用的生产 agent 工作流
- 对 agent 出站请求做 SSRF 防护与驻留/零保留策略校验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Open-source Rust agent runtime and SDK for production AI workflows — compiled policy guardrails, exact integer spen
> L34: - **Five-dialect streaming, post-quantum TLS, and SSRF defense (`allen-model`, `allen-credentials`, `allen-http`):*
> L51: - Layer 3 & 4 — Headless Runtime, Harness & High-Level Agent SDK — `SessionRuntime`, `ToolRegistry`, `RuntimeHook`/

## 星数曲线

```mermaid
xychart-beta
    title "National-Compute/allen 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-12-18 21 → 2027-01-02 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `96183cda98d8` · [字段定义](../../DATASET.md)*
