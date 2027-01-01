# kyegomez/swarms

⭐ 7,510 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kyegomez/swarms) · [官网](https://docs.swarms.world) · 个人维护

**企业级多 Agent 编排 Python 框架，用于构建部署多智能体系统**

一个 Python 多智能体编排框架，以 Agent（LLM+工具+内存）为基础单元，提供 SequentialWorkflow、ConcurrentWorkflow、GraphWorkflow、MixtureOfAgents、HierarchicalSwarm、GroupChat、SwarmRouter 等预置架构（自称 60+ 种）。支持 MCP 集成与 MCPDeployer 将 agent/swarm 暴露为 MCP 服务器，AutoSwarmBuilder 可从任务描述自动生成 agent 与工作流。面向生产环境构建与扩展多智能体系统的开发者。限制：依赖外部 LLM API key（OpenAI/Anthropic/Groq 等）。安装支持 pip、源码与官方 Docker 镜像（Python 3.13）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预置多种多智能体编排架构（顺序/并发/图 DAG/层级/群聊等，自称 60+）
- MCP 集成：agent 可接入 MCP 服务器工具，也可通过 MCPDeployer 被部署为 MCP 服务器
- AutoSwarmBuilder 从任务描述自动生成 agent、提示词与工作流
- 支持 pip / 源码 / Docker Hub 官方镜像（linux/amd64 与 arm64）安装

## 适用场景

- 构建多 agent 协作的顺序或并行任务流水线
- 把已有 agent 封装成 MCP 服务器供其他 agent 调用
- 快速原型化一个 agent 团队而不手动逐个配置
- 需要层级规划与任务分发的复杂项目管理流程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: > Swarms, The Enterprise-Grade Production-Ready Multi-Agent Orchestration Framework
> L21: Build, deploy, and scale high-performance multi-agent systems with Swarms Python, a fast, flexible, and optimized a
> L143: ## Available Multi-Agent Architectures

## 星数曲线

```mermaid
xychart-beta
    title "kyegomez/swarms 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7405 --> 7519
    line [7414, 7417, 7422, 7423, 7426, 7428, 7433, 7439, 7442, 7443, 7445, 7448, 7454, 7462, 7461, 7464, 7474, 7479, 7481, 7484, 7486, 7487, 7490, 7503, 7505, 7510]
```

2026-12-03 7,414 → 2027-01-01 7,510（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `235fe8cd29fe` · [字段定义](../../DATASET.md)*
