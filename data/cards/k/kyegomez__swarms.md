# kyegomez/swarms

⭐ 7,484 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kyegomez/swarms) · [官网](https://docs.swarms.world) · 个人维护 · 中文 README

**企业级多智能体编排 Python 框架：构建部署多 Agent 系统**

Swarms 是一个 Python 多智能体编排框架，用户通过 Agent 类创建由 LLM、工具与记忆构成的自主智能体，再以 SequentialWorkflow、ConcurrentWorkflow、GraphWorkflow、HierarchicalSwarm 等多种预置结构组合运行，README 称共有 60+ 种结构。支持 MCP 集成（作为客户端取工具，或经 MCPDeployer 将 Agent 发布为 MCP 服务器）、max_loops=auto 自主循环、AutoSwarmBuilder 从任务描述自动生成智能体团队。经 pip、源码或 Docker 镜像安装，模型调用需配置 OpenAI/Anthropic/Groq 等 API key。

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

- 10 种预置多智能体编排结构（顺序/并发/DAG/层级/群聊等），另有 60+ 种可用
- MCP 双向集成：Agent 可接入 MCP 服务器取工具，也可经 MCPDeployer 发布为带鉴权的 MCP 服务器
- AutoSwarmBuilder 从任务描述自动生成 Agent、提示词与工作流
- 提供 llms.txt 与 Docs MCP server 供 AI 编码助手检索文档

## 适用场景

- 将研究员、写手等多个 Agent 串成顺序工作流生成报告
- 用 DAG 或并发结构编排高吞吐的批量分析任务
- 把已有 Agent 发布为 MCP 服务供其他 Agent 调用
- 从任务描述快速自动生成一套多 Agent 团队做原型

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L37: > Swarms, The Enterprise-Grade Production-Ready Multi-Agent Orchestration Framework
> L39: Build, deploy, and scale high-performance multi-agent systems with Swarms Python, a fast, flexible, and optimized a
> L163: `swarms` provides a variety of powerful, pre-built multi-agent architectures enabling you to orchestrate agents in

## 星数曲线

```mermaid
xychart-beta
    title "kyegomez/swarms 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7386 --> 7489
    line [7394, 7400, 7404, 7407, 7408, 7414, 7417, 7422, 7423, 7426, 7428, 7433, 7439, 7442, 7443, 7445, 7448, 7454, 7462, 7461, 7464, 7474, 7479, 7481, 7481]
```

2026-11-25 7,394 → 2026-12-24 7,481（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `014fca3626fe` · [字段定义](../../DATASET.md)*
