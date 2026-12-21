# thevpc/naru

⭐ 19 · Java · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/thevpc/naru) · 个人维护

**给 JVM 开发者的持久化 actor 式 AI agent 运行时**

NARU 是一个通用 Java agent 运行时与微内核风格平台，可作为库嵌入或作为完整应用启动。提供可插拔持久化的会话存储（支持 checkpoint/save/load）、并发任务调度与 durable 事件、REPL 脚本化运行，以及模型评估命令（编译、测试、隐藏验收测试的确定性打分）。通过扩展点组合模型、工具与会话存储；当前工具偏软件开发场景，且 backend turn API 尚处于 early 状态，README 列有大量待完成的可靠性 TODO。经 Nuts 包管理器分发。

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

- 可插拔持久化会话存储，支持 checkpoint、save、load
- 并发任务运行时：durable 事件、waits、routines、任务局部状态
- 支持多 LLM 提供方与本地运行时，可按任务选模型并流式输出
- /assess 以确定性打分评估模型，/assess sweep 按难度分级比较多个模型

## 适用场景

- 在 JVM 应用中嵌入可持久化的 agent 会话与任务调度
- 用确定性基准对多个模型做编码能力评估与分级比较
- 以 REPL/routine 方式编排多阶段开发任务（定位问题、生成补丁等）

## 场景标签

`Agent 框架` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A durable, actor-based AI agent runtime for the JVM.
> L57: context, and execution policy. The more useful label is **agent runtime/platform** because
> L8: NARU is a general-purpose Java agent runtime and microkernel-style platform. It is

## 星数曲线

```mermaid
xychart-beta
    title "thevpc/naru 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-11-22 17 → 2026-12-21 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `12851517dbc7` · [字段定义](../../DATASET.md)*
