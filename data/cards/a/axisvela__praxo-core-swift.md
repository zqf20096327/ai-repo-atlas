# axisvela/praxo-core-swift

⭐ 4 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/axisvela/praxo-core-swift) · [官网](https://axisvela.github.io/praxo-core/languages/swift/) · 组织维护 · 中文 README

**Swift 可嵌入 AI agent 框架：策略、工具、事件与检查点**

PRAXO-CORE 合约的 Swift 实现，面向在自己应用中嵌入 agent 执行循环的开发者。提供原生 Swift agent 循环、工具注册与分发、策略钩子、HITL 审批决策、事件、内存、检查点与上下文预算；内置 OpenAI 兼容、Anthropic、Gemini 适配器（流式支持前两者）与 MCP、OpenTelemetry、Harmovela 事件汇、检索器及同步委托的接入缝隙。Core 本身不是模型提供方或托管服务，凭据、重试与持久状态由应用持有；Swift 路径以 Go 为参考实现，未声称完全特性对齐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Swift agent 循环：工具注册分发、策略钩子、HITL approve/edit/reject 决策
- OpenAI 兼容、Anthropic、Gemini 适配器，支持流式与可注入传输
- MCP、OpenTelemetry、Harmovela 事件汇、检索器与子 agent 同步委托缝隙
- 11 组一致性向量、XCTest 覆盖与 API 快照，MIT 许可且无外部依赖

## 适用场景

- 在 Swift 应用中嵌入带策略管控与人工审批的 agent 执行循环
- 通过 OpenAI 兼容或 Anthropic/Gemini 适配器接入模型并做流式输出
- 为 agent 运行实现检查点恢复、上下文预算与事件观测（OTLP/HTTP）
- 以一致性向量测试验证 agent 框架实现是否合规

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: - A native Swift agent loop with tool registration and dispatch.
> L18: - Core is an execution framework, not a model provider, hosted agent service,
> L76: agent loop. It also includes

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-swift 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-29 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `818ed25e2556` · [字段定义](../../DATASET.md)*
