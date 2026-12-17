# sagents-ai/sagents

⭐ 281 · Elixir · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/sagents-ai/sagents) · 个人维护

**为 Elixir 开发者提供构建交互式 AI Agent 的编排框架**

基于 Elixir LangChain 库之上的 Agent 编排层：每个 Agent 以受监督的 OTP GenServer 进程运行，提供 HITL 审批中间件（支持并行工具调用逐项批准/拒绝）、SubAgent 委托、`until_tool` 结构化完成、可组合的执行模式流水线、Phoenix LiveView/PubSub 实时事件、Horde 集群分发与可选状态持久化。通过 `mix sagents.setup` 生成器生成持久化层、工厂与协调器模块。文档说明简单 CLI/批处理场景可仅用 LangChain，非交互后台 Agent 可省略 UI 中间件运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HITL 权限系统，可对并行工具调用逐项 approve/edit/reject，中断可向父级传播
- Agent 运行循环为显式 Elixir 流水线，内置步骤可混合替换或自定义
- 基于 Horde 的可选集群分发，含状态迁移与角色/分区成员配置
- mix sagents.setup 一键生成会话持久化、工厂与协调器模块

## 适用场景

- 在 Phoenix LiveView 应用中实现带人工审批的实时 AI 对话
- 需要每个会话有隔离、可持久化 Agent 进程的多并发场景
- 跨 Elixir 集群节点运行并迁移 Agent 状态
- 后台运行无 UI 的 Agent 并用调试器查看其状态与事件流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: - **Human-In-The-Loop (HITL)** - Customizable permission system that pauses execution for approval on sensitive oper
> L29: Sagents is designed for Elixir developers building **interactive AI applications** where:
> L71: Sagents builds on the Elixir LangChain library for LLM integration. To use Sagents, you need to configure an LLM pr

## 星数曲线

```mermaid
xychart-beta
    title "sagents-ai/sagents 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-17"]
    y-axis "stars" 279 --> 282
    line [280, 281, 281]
```

2026-11-18 280 → 2026-12-17 281（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d2ee9773c11a` · [字段定义](../../DATASET.md)*
