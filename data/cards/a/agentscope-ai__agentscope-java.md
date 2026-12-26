# agentscope-ai/agentscope-java

⭐ 6,737 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentscope-ai/agentscope-java) · [官网](https://java.agentscope.io/) · 组织维护 · 中文 README

**Java 版 Agent 开发框架：构建分布式、可长时运行的生产级智能体**

AgentScope Java 2.0 是面向 Java 开发者的 Agent 构建框架，提供事件流（32 种类型化事件）、工具调用权限控制（allow/approve/deny）、中间件拦截、本地/Docker/Kubernetes/E2B 沙箱执行、多 Agent 编排（agent_spawn/agent_send）与分布式会话管理（Redis/MySQL/PostgreSQL 等状态存储、跨副本会话恢复）。模型接入以独立扩展模块提供（DashScope/OpenAI/Anthropic/Gemini/Ollama）。需 JDK 17+，通过 Maven 引入。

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

- 32 种类型化事件的事件流，支持实时前端渲染与人在环确认
- 三层沙箱执行：本地子进程/Docker/Kubernetes/E2B 云沙箱，含快照恢复
- 分层记忆与自动上下文压缩；成功模式自动保存为 Markdown 技能跨会话复用
- 无状态水平扩展设计，支持零停机滚动部署下的会话恢复

## 适用场景

- 在 Java 技术栈中构建企业级多 Agent 应用
- 需要工具调用审批与沙箱隔离的安全执行场景
- 多租户、可滚动重启的分布式 Agent 部署
- 长时间运行任务的会话持久化与中断恢复

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L48: AgentScope Java 2.0 is a production-ready framework for building distributed, enterprise-grade agents, providing es
> L55: - **Distributed Deployment** → True distributed session and memory management (Redis / MySQL / PostgreSQL / OSS / C

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/agentscope-java 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6468 --> 6761
    line [6492, 6507, 6511, 6516, 6533, 6553, 6569, 6577, 6582, 6585, 6598, 6622, 6632, 6639, 6642, 6648, 6663, 6668, 6684, 6693, 6695, 6699, 6709, 6716, 6720, 6722, 6737]
```

2026-11-27 6,492 → 2026-12-26 6,737（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `556dce3ea5e8` · [字段定义](../../DATASET.md)*
