# thevpc/naru

⭐ 19 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/thevpc/naru) · 个人维护

**JVM 上的持久化 actor 模型 AI agent 运行时**

NARU 是一个面向 JVM 的通用 Java agent 运行时与微内核式平台，可作为库嵌入或作为完整应用启动。核心机制包括：通过 NaruSessionStore 契约的可插拔持久化、支持 checkpoint/保存/加载的持久会话、多任务并发调度与事件等待、可脚本化 REPL 与运行时可改写的 routine。通过 Nuts 包管理器分发，当前工具集偏软件开发场景（文件系统、shell、Git、Java 开发等），README 明确说明这只是已实现的用例而非运行时上限。后端 turn API 标注为 early，多项验收测试仍在 TODO 清单中。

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

- 持久化会话支持 checkpoint、保存与加载
- 多任务并发调度，单任务阻塞不阻塞其他任务
- /assess 以编译/测试/隐藏验收测试对模型做确定性打分并分档对比
- 微内核式扩展点组合：模型、工具、会话存储均可插拔

## 适用场景

- 在 JVM 应用中嵌入带持久会话的 agent 运行时
- 用 routine 编排多阶段代码修复流程
- 对多个模型在同一编码项目上做确定性评测

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A durable, actor-based AI agent runtime for the JVM.
> L8: NARU is a general-purpose Java agent runtime and microkernel-style platform. It is
> L57: context, and execution policy. The more useful label is **agent runtime/platform** because

## 星数曲线

```mermaid
xychart-beta
    title "thevpc/naru 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a9d53b688b1` · [字段定义](../../DATASET.md)*
