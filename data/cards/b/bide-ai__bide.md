# bide-ai/bide

⭐ 10 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/bide-ai/bide) · [官网](https://bide-ai.com) · 组织维护

**给金融等高风险场景的 Go 开发者构建可审计的持久化 AI Agent**

一个 Go 语言库，用于构建涉及资金操作、记录变更等受审计场景的 AI Agent。通过一个 append-only 日志提供五项保证：副作用至多执行一次、单进程支持数千并发持久运行、基于 RFC 6962 的可离线验证审计链、机器验证收敛条件的共享状态、k-of-n 签名审批（职责分离）。支持 Sleep/WaitUntil 定时器、Waker 插件、durable Interrupt 人工介入、金额上限与 taint 策略等实验性控制。存储通过适配器接入 SQLite/Postgres，无需额外集群；状态为 v0，要求 Go 1.27。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- at-most-once 副作用执行：崩溃后不重复触发扣款等非幂等操作
- RFC 6962 Merkle 证明的审计链，可离线验证 inclusion/consistency
- k-of-n 签名审批（排除请求者）与通知送达回执校验
- 内置崩溃注入基准（chaos/）与跨 SDK 结果对比

## 适用场景

- 构建会执行扣款、退款等资金操作的 AI Agent
- 无人值守的 ambient agent 需要崩溃安全与事后可证明
- 审计方需离线验证 Agent 历史记录未被篡改
- 外部内容触发副作用前需人工审批闸门

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A Go framework for AI agents that move money: risky calls approved, every action recorded and verifiable.
> L20: One append-only journal, in a plain-Go library, gives five guarantees:
> L63: The agent loop is ordinary Go: call the model, run the tools, repeat. The five guarantees come from the durable, ap

## 星数曲线

```mermaid
xychart-beta
    title "bide-ai/bide 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-22", "2026-10-26", "2026-11-06", "2026-11-08", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3 --> 11
    line [4, 6, 7, 6, 8, 10, 10]
```

2026-10-18 4 → 2026-12-05 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7945f10381a8` · [字段定义](../../DATASET.md)*
