# christopherkarani/Swarm

⭐ 591 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/christopherkarani/Swarm) · [官网](https://christopherkarani.github.io/Swarm/) · 个人维护

**Swift 原生 agent 运行时：类型安全工具、端侧推理与多智能体工作流**

面向 Swift 开发者的 agent 运行时库：通过 @Tool 宏在编译期从 Swift 类型生成工具 schema，提供 Workflow（顺序/并行/路由/超时）与 Job（共享笔记与任务分派）两种编排原语，并支持记忆（对话/滑动窗口/向量/摘要/混合）、guardrails、流式输出、checkpoint/resume、MCP 工具桥接与 OpenTelemetry 追踪。推理路径可插拔，默认走 Apple Foundation Models 端侧推理，也可切换 Ollama、LM Studio 或 OpenAI 兼容 API。要求 Swift 6.2+，Linux 上部分 Apple 专属功能不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @Tool 宏在编译期从 Swift 类型生成工具 schema
- Apple Foundation Models 端侧推理与 PCC 私有云计算路径
- Workflow/Job 两种多智能体编排原语
- 记忆、guardrails、重试熔断、checkpoint/resume、MCP 与 OpenTelemetry

## 适用场景

- 为 iOS/macOS 应用构建带工具调用的端侧 agent
- 搭建可 checkpoint 恢复的多智能体工作流
- 开发/私有部署场景下用本地模型运行同一套 agent 逻辑
- 需要对输入输出和工具参数做校验护栏的应用

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: Swarm is a Swift-native agent runtime for type-safe tools, on-device Apple
> L68: The `@Tool` macro generates tool schemas from Swift types at compile time.
> L113: Every agent uses a pluggable `InferenceProvider`. The agent loop stays the

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/Swarm 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 588 --> 592
    line [589, 590, 591, 590, 591, 591]
```

2026-12-04 589 → 2027-01-02 591（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `36fe08932bd2` · [字段定义](../../DATASET.md)*
