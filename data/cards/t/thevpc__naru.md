# thevpc/naru

⭐ 19 · Java · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/thevpc/naru) · 个人维护

**JVM 上的持久化 actor 式 AI agent 运行时**

NARU 是面向 JVM 的通用 Java agent 运行时与微内核风格平台，可作为库嵌入或作为完整应用启动。提供可插拔持久化的 durable 会话（checkpoint/save/load）、并发任务调度与 durable 事件协调、可脚本化 REPL、模型评估（/assess 编译+测试确定性打分、/assess sweep 按难度分层比较模型）以及后端 turn API。通过 Nuts 包管理器分发，当前内置工具偏向软件开发场景；支持多模型按任务选择、流式输出与 prompt 上下文缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化会话支持 checkpoint、save、load，存储实现可替换为自有数据库
- 并发任务运行时以 durable 事件协调，单个阻塞的 LLM 调用不阻塞其他任务
- /assess 以编译、测试与隐藏验收测试对模型做确定性打分并分层比较
- 微内核扩展点：模型、工具、会话存储、会话扩展均可插拔组合

## 适用场景

- 在 JVM 项目中嵌入一个可持久化的 agent 运行时
- 对多个模型在同一编码基准上做确定性评估与对比
- 用脚本化 routine 编排多阶段 bug 修复等 agent 工作流
- 需要会话休眠与恢复的长时 agent 应用

## 场景标签

`Agent 框架` `模型评测` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A durable, actor-based AI agent runtime for the JVM.
> L56: context, and execution policy. The more useful label is **agent runtime/platform** because
> L73: NARU is distributed as a **package inside Nuts** — a fast, lightweight JVM package manager (similar to how `npm` or

## 星数曲线

```mermaid
xychart-beta
    title "thevpc/naru 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-29 19 → 2026-12-28 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `03d088afe241` · [字段定义](../../DATASET.md)*
