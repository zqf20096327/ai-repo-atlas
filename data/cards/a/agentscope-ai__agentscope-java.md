# agentscope-ai/agentscope-java

⭐ 6,716 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/agentscope-ai/agentscope-java) · [官网](https://java.agentscope.io/) · 组织维护 · 中文 README

**面向企业开发者的分布式生产级 Java Agent 框架**

AgentScope Java 2.0 是构建分布式、长时间运行 agent 的 Java 框架，发布于 Maven Central（io.agentscope）。核心机制包括：32 类类型化事件的统一事件流、工具调用三级权限控制（allow/approve/deny）、AOP 风格中间件、本地/Docker/Kubernetes/E2B 沙箱执行、agent_spawn 子代理编排，以及基于 Redis/MySQL/PostgreSQL 等后端的分布式会话管理与跨副本恢复。要求 JDK 17+，模型提供方以独立扩展模块形式接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 类类型化事件流支持实时前端渲染与 HITL
- 三级权限引擎：敏感工具需用户审批
- 会话/内存分布式管理，支持跨副本恢复与滚动部署
- 分层记忆与自动上下文压缩（MEMORY.md + 磁盘事实日志）

## 适用场景

- 在企业 Java 系统中构建多租户、可水平扩展的 agent 服务
- 需要人工审批敏感工具调用的受控 agent 执行
- 长时间运行任务的会话持久化与中断恢复
- 多子代理编排与运行时事件转发

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L48: AgentScope Java 2.0 is a production-ready framework for building distributed, enterprise-grade agents, providing es
> L82: > AgentScope Java requires **JDK 17** or higher.
> L104: Other options: `agentscope-extensions-model-openai`, `agentscope-extensions-model-anthropic`, `agentscope-extensio

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-java 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6423 --> 6742
    line [6449, 6461, 6477, 6492, 6507, 6511, 6516, 6533, 6553, 6569, 6577, 6582, 6585, 6598, 6622, 6632, 6639, 6642, 6648, 6663, 6668, 6684, 6693, 6695, 6699, 6709, 6716]
```

2026-11-24 6,449 → 2026-12-23 6,716（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4366d6619572` · [字段定义](../../DATASET.md)*
