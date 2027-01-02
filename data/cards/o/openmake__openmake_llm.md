# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地模型、Agent 与 MCP 工具**

OpenMake 是一个自托管的 AI 工作区与 Agent 运行时，面向使用本地、开放权重或 OpenAI 兼容模型的用户。核心机制是 Planner 将单个请求拆分为搜索、推理、图像生成等任务，按角色（agent/judge/research/planner 等）与能力（视觉、语音、代码）路由到不同模型，经 LiteLLM 网关统一调度。Agent 在 Docker 沙箱中执行代码、浏览网页，支持审批策略、检查点恢复与并行子 Agent。部署通过一条安装脚本完成，运行于 Linux/macOS/WSL2，依赖 Node.js、Docker、PostgreSQL 与 Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner 将请求拆分为多任务并按角色/能力路由到不同模型
- Agent 运行时支持审批策略、任务持久化、并行子 Agent 与 Docker 沙箱执行
- 支持 MCP 目录、Claude Code 风格插件与技能适配
- BYOK：API key 以 AES-256-GCM 加密存储，带 token 预算与 OpenAI 兼容 API 集成

## 适用场景

- 在自有服务器上用本地模型做带引用的深度研究报告
- 给 Agent 下达目标，让其在沙箱中规划并执行多步任务
- 按能力（视觉/语音/图像）分别接入不同模型并对比输出

## 场景标签

`模型网关` `多智能体` `AI 助手` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L5:  OpenMake orchestrates specialized models, agents, MCP tools, research, and sandboxed execution
> L42: Most self-hosted AI interfaces help you **talk to a model**. OpenMake is designed to **coordinate models, tools, an

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-17", "2027-01-02"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-12-03 45 → 2027-01-02 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `959872c2d3ce` · [字段定义](../../DATASET.md)*
