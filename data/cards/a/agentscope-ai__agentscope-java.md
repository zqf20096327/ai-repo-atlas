# agentscope-ai/agentscope-java

⭐ 6,598 · Java · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/agentscope-ai/agentscope-java) · [官网](https://java.agentscope.io/) · 组织维护 · 中文 README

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6265 --> 6614
    line [6294, 6320, 6334, 6351, 6364, 6367, 6374, 6386, 6401, 6411, 6423, 6437, 6444, 6449, 6461, 6477, 6492, 6507, 6511, 6516, 6533, 6553, 6569, 6577, 6582, 6585, 6585]
```

2026-11-08 6,294 → 2026-12-08 6,585（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4366d6619572` · [字段定义](../../DATASET.md)*
