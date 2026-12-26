# christopherkarani/Swarm

⭐ 590 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/christopherkarani/Swarm) · [官网](https://christopherkarani.github.io/Swarm/) · 个人维护

**给 iOS/macOS 开发者的 Swift 原生 AI agent 运行时**

Swift 原生的 agent 运行时库，通过 Swift Package Manager 分发。核心能力：@Tool 宏在编译期从 Swift 类型生成工具 schema（类型安全）、可组合的 Workflow/Job 编排（顺序、并行、路由、检查点恢复）、多种记忆策略、输入输出护栏、重试与故障转移、流式事件、MCP 工具桥接和 OpenTelemetry 追踪。推理后端可插拔：支持 Apple Foundation Models 设备端推理，以及 Ollama、LM Studio 等 OpenAI 兼容 API。默认包为精简核心，通过 traits 启用可选模块。要求 Swift 6.2+，Linux 部分功能受限。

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
- Workflow/Job 支持顺序、并行、路由编排与检查点恢复
- 支持 Apple Foundation Models 设备端推理与 OpenAI 兼容后端可插拔切换
- 内置记忆、护栏、重试/故障转移、流式与 OpenTelemetry 追踪

## 适用场景

- 在 iOS/macOS 应用中构建带工具调用的设备端 AI agent
- 用类型安全的 Swift 工具替代手写 JSON schema
- 搭建多 agent 顺序/并行流水线并支持断点恢复
- 私有化部署时用 Ollama/LM Studio 本地模型驱动 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Swarm is a Swift-native agent runtime for type-safe tools, on-device Apple
> L113: Every agent uses a pluggable `InferenceProvider`. The agent loop stays the
> L164: |MCP|Discover and bridge Model Context Protocol tools.|

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/Swarm 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-26"]
    y-axis "stars" 587 --> 591
    line [588, 589, 590, 590]
```

2026-11-27 588 → 2026-12-26 590（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `13d326f81cdf` · [字段定义](../../DATASET.md)*
