# sagents-ai/sagents

⭐ 281 · Elixir · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/sagents-ai/sagents) · 组织维护

**Elixir 交互式 AI agent 编排库：OTP 监督+HITL 审批**

基于 Elixir LangChain 库的 agent 编排层：每个 agent 运行为受监督的 OTP GenServer，执行循环由可组合的管道步骤构成，提供 HumanInTheLoop 审批（可对并行工具调用逐项 approve/edit/reject）、SubAgent 委派、until_tool 结构化终止、虚拟文件系统、状态持久化、Horde 集群分发与 Phoenix LiveView/PubSub 实时事件推送。面向构建交互式 AI 应用的 Elixir 开发者；CLI 或批处理场景提示可直接用核心 LangChain 库。通过 mix.exs 依赖引入，LLM 需配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HITL 权限系统，支持并行工具调用的逐项审批与中断向上传播
- 显式管道式执行模式（call_llm/execute_tools/check_pre_tool_hitl 等步骤可混搭或自写）
- SubAgent 委派与 until_tool 结构化完成契约
- 可选 Horde 集群分发、状态持久化与 LiveView 实时事件

## 适用场景

- 在 Phoenix 应用中构建需人工审批敏感操作的对话式 agent
- 多并发会话需要隔离 agent 进程与跨会话状态持久化
- 后台批量 agent 任务需要 OTP 监督与集群分发
- 需要结构化输出契约（强制调用指定工具收尾）的 agent 流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: Sagents is designed for Elixir developers building **interactive AI applications** where:
> L37: If you're building a simple CLI tool or batch processing pipeline, the core LangChain library may be sufficient. Sa
> L71: Sagents builds on the Elixir LangChain library for LLM integration. To use Sagents, you need to configure an LLM pr

## 星数曲线

```mermaid
xychart-beta
    title "sagents-ai/sagents 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 280 --> 282
    line [281, 281]
```

2026-11-27 281 → 2026-12-26 281（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `da789c33f055` · [字段定义](../../DATASET.md)*
