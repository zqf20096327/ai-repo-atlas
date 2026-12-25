# bsorrentino/LangGraph-Swift

⭐ 94 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bsorrentino/LangGraph-Swift) · [官网](https://bsorrentino.github.io/LangGraph-Swift/documentation/langgraph/) · 个人维护

**Swift 版 LangGraph：在 Apple 生态构建 LLM Agent 图架构**

LangGraph 的 Swift 移植库，与 LangChain-Swift 配合使用，用于构建有状态、多角色的 LLM 应用。提供 StateGraph、节点/边/条件边、入口点、状态 Schema 与 Reducer、子图、异步与流式支持；通过 Checkpoints 实现保存/回放与多线程运行，支持断点暂停与恢复（需提供 CheckpointSaver 与 ThreadId）。通过 SwiftPM 添加依赖集成，附 LangChainDemo 中的 AgentExecutor 移植示例。图可视化（PlantUML/Mermaid）尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- StateGraph 图编排：节点、条件边、入口点、子图
- Checkpoint 保存/回放与断点暂停恢复（MemoryCheckpointSaver）
- 异步与流式支持，可与 LangChain-Swift 集成
- 通过 SwiftPM 添加依赖即可使用

## 适用场景

- 在 iOS/macOS 应用中构建 LLM Agent 工作流
- 用 Swift 编排带状态的多节点 AI 图架构
- 实现可暂停恢复的多轮 Agent 会话（checkpoint）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: 🚀 LangGraph for Swift. A library for building stateful, multi-actor applications with LLMs, developed to work with [
> L6: > It is a porting of original [LangGraph] from [LangChain AI project][langchain.ai] in Swift fashion
> L22: - [x] Async support

## 星数曲线

```mermaid
xychart-beta
    title "bsorrentino/LangGraph-Swift 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-25"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-12-09 93 → 2026-12-25 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `39dbd3fc33cd` · [字段定义](../../DATASET.md)*
