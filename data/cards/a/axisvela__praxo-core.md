# axisvela/praxo-core

⭐ 16 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/axisvela/praxo-core) · [官网](https://axisvela.github.io/praxo-core/) · 组织维护 · 中文 README

**为在自己产品中嵌入治理型 agent 的开发者提供框架**

PRAXO-CORE 是一个 MIT 许可的可嵌入 agent 框架，提供 agent 循环、模型抽象、工具契约、策略钩子、HITL 审批、checkpoint/session 契约、结构化事件与可选 OpenTelemetry 集成。开发者选择语言实现并安装发布的包即可使用，支持自有模型提供商与适配器，不强制使用 AxisVela 产品。README 明确其为框架而非托管服务、向量库或聊天 UI；各语言实现的特性覆盖由声明与测试证据界定，不保证与 Go 实现完全对等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多语言实现（Go/Python/TypeScript/Java/Rust 等 11 种起步语言）共享规范契约
- 策略钩子、工具授权与 HITL 集成的治理机制
- checkpoint/session 契约支持消息历史延续与应用侧恢复
- 提供商中立：模型、记忆、工具、检索、沙箱均为可接接口

## 适用场景

- 在自己的产品中嵌入带策略控制的 agent 执行内核
- 对 agent 工具调用做 allow/deny 检查与最终重授权
- 构建需要 HITL 审批与事件追踪的业务场景 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **An embeddable MIT-licensed agent framework with explicit policy controls,
> L12: PRAXO-CORE (also written praxocore) lets you build governed agents inside your own
> L88: It is a framework, not a hosted agent service, vector database, model provider,

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-17", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-02 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `20f12b095555` · [字段定义](../../DATASET.md)*
