# voocel/agentcore

⭐ 76 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/voocel/agentcore) · 个人维护 · 中文 README

**Go 开发者的 AI agent 构建库：模型循环调用工具直至完成任务**

一个基于 litellm 的 Go 库，位于模型 SDK 与应用之间，提供 agent 运行循环：模型逐轮调用工具直到任务结束。机制上采用无状态循环（调用方持有历史）、顺序事件回调（MessageStart/End、ToolStart/End、Retry、RunEnd 等）、工具调用审批中间件、超限前的历史压缩（Summarizer）、子 agent 委托（并行/链式/后台）与后台任务运行时。内置 read/write/edit/bash/glob/grep 等编码工具与 tool_search 延迟加载。要求 Go 1.26+，bash 工具需 POSIX shell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无状态 agent 循环：Run 接收并返回历史，调用方掌握存储策略
- 有序事件系统：每次响应与工具调用经单一回调推送，错误可拦截入史
- 子 agent 委托：支持并行（8 个）、链式、后台运行与嵌套深度限制
- 历史压缩（Compactor）：上下文超限或溢出时以摘要替换旧历史并重试调用

## 适用场景

- 用 Go 构建能调用工具完成任务的 AI agent 应用
- 搭建多 agent 协作系统（并行/链式子任务委托）
- 需要工具调用审批与审计中间件的企业 agent 场景
- 长对话应用需要在上下文溢出时自动压缩历史

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AgentCore** is a small Go library for building AI agents: a model that calls tools, turn by turn, until its task i
> L17: AgentCore sits between a model SDK and an application:
> L25: - **Built on litellm, not wrapping it.** A message is litellm blocks with a role; streamed events are litellm event

## 星数曲线

```mermaid
xychart-beta
    title "voocel/agentcore 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-28", "2026-12-29"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 76]
```

2026-11-30 73 → 2026-12-29 76（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a5570ef0e846` · [字段定义](../../DATASET.md)*
