# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地/开放权重模型与 agent 协作**

OpenMake 是自托管的开源 AI 工作区与 agent 运行时，通过 LiteLLM 网关接入本地 vLLM、Ollama 或任意 OpenAI 兼容端点，支持 BYOK。Planner 将单个请求拆分为搜索、推理、图像生成等多能力任务并行执行。Agent 运行时支持多轮工具调用、审批策略、Docker 沙箱代码执行、并行子代理与目标判定；提供 Deep Research、23 个内置工具、MCP 服务器目录与技能扩展安装。通过一键安装脚本部署，依赖 Docker、PostgreSQL、Redis，经 PM2 运行。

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

- Planner 将请求拆分为多能力任务并路由到指定模型
- Agent 运行时：审批策略、Docker 沙箱执行、并行子代理、目标判定
- 模型角色与按能力分配（视觉/图像/语音/代码），未分配能力明确报告不可用
- Deep Research 引用报告可导出 PDF/DOCX，MCP 服务器可运行于隔离容器

## 适用场景

- 在自有服务器上编排多个本地模型协作完成复杂请求
- 给 agent 下达目标并按审批策略控制风险步骤
- 跨多个搜索源做带引用的深度研究报告
- 通过 MCP 接入外部服务并隔离运行

## 场景标签

`AI 助手` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  OpenMake orchestrates specialized models, agents, MCP tools, research, and sandboxed execution
> L42: Most self-hosted AI interfaces help you **talk to a model**. OpenMake is designed to **coordinate models, tools, an
> L52: These projects sit at different layers, and they are not mutually exclusive: OpenMake serves local models through v

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-20 44 → 2026-12-19 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `68fbe36c2134` · [字段定义](../../DATASET.md)*
