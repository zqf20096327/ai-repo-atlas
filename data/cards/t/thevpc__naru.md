# thevpc/naru

⭐ 20 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/thevpc/naru) · 个人维护

**JVM 上的持久化 actor 式 AI agent 运行时与微内核平台**

面向 JVM 的通用 Java agent 运行时，可作为嵌入式库或完整应用运行。核心机制包括：可插拔持久化的 durable session（支持 checkpoint/保存/加载）、多任务并发调度与事件等待语义、可脚本化 REPL、微内核式扩展点组合。接入 Ollama、llama.cpp 及多家云端 LLM 提供方，按任务选模型并流式输出；内置文件系统、shell、Git、MCP 等工具扩展，并提供基于确定性评分的模型评估命令。当前工具侧重软件开发场景，官方声明这只是首个实现领域而非运行时的边界。通过 Nuts 包管理器分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可插拔持久化的 durable session：checkpoint、保存、加载与 turn 间休眠
- 并发任务运行时：durable 事件、等待、routine 与任务局部状态
- 接入 Ollama/llama.cpp 及多家云端 provider，按任务选模型并支持流式输出
- /assess 以确定性评分（编译/测试/隐藏验收测试）对比多模型

## 适用场景

- 在 JVM 项目中嵌入一个可持久化恢复的 agent 运行时
- 用 REPL 脚本编排多阶段 bug 修复等 LLM 工作流
- 并行跑多个 LLM 任务，单次长调用不阻塞其他任务
- 用确定性基准对比多个模型在各难度档位的表现

## 场景标签

`Agent 框架` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A durable, actor-based AI agent runtime for the JVM.
> L8: NARU is a general-purpose Java agent runtime and microkernel-style platform. It is
> L56: context, and execution policy. The more useful label is **agent runtime/platform** because

## 星数曲线

```mermaid
xychart-beta
    title "thevpc/naru 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-03 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `befc5077056d` · [字段定义](../../DATASET.md)*
