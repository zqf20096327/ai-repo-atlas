# MiiFlow/miiflow-agent

⭐ 20 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MiiFlow/miiflow-agent) · [官网](https://www.miiflow.ai) · 组织维护

**Python Agent 框架库：统一多 LLM 接入并运行 ReAct 循环**

miiflow-agent 是一个 Python 库，定位为 LLM agent 的运行骨架（harness）：实现统一的 ReAct 循环（AgentType.REACT 与 SINGLE_HOP 两种模式），提供 @tool 工具定义（基于类型提示生成 schema）、子代理分发（带深度/循环/预算限制）、PRE_TOOL_USE 钩子实现工具审批与 plan 模式、Checkpoint 暂停恢复、上下文压缩引擎、类型化事件流（含 AG-UI 输出）与 OpenInference 追踪。同一 agent 可切换 9 个 provider。需 Python 3.11.5–3.12，通过 pip 安装，provider SDK 为可选 extra。README 自述其运行 Miiflow 的生产 agent 流量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 ReAct 循环，支持 @tool、并行工具执行与写入类调用顺序化
- Checkpoint 暂停/恢复机制：工具审批、澄清提问、plan 模式批准
- 上下文引擎对整请求（提示+schema+消息）计量并压缩历史
- 类型化事件流与 AG-UI 协议输出、OpenInference/Phoenix 追踪

## 适用场景

- 为产品构建可切换底层模型的 agent，不绑定单一模型家族
- 需要人工审批写入类工具调用的人机协同流程
- 长时间运行的 agent 需要上下文压缩与故障恢复
- 接入 MCP 服务器并控制大型工具目录的提示词体积

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: A model call is easy. The hard part of an agent is the **harness** around it: the loop that decides when to call too
> L11: **miiflow-agent is that harness, as a Python library.** It plays the same role as the Claude Agent SDK, but it is n
> L106: miiflow-agent runs a **single, unified ReAct loop**. Each turn the model emits either tool calls (the loop continu

## 星数曲线

```mermaid
xychart-beta
    title "MiiFlow/miiflow-agent 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-16", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0227294d9326` · [字段定义](../../DATASET.md)*
