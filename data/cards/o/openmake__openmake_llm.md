# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地模型、Agent 与 MCP 工具**

OpenMake 是一个自托管的开源 AI 工作区与 Agent 运行时，通过 LiteLLM 网关接入 vLLM、Ollama 或任意 OpenAI 兼容端点，按角色（planner/judge/research 等）与能力（视觉、图像、语音）分配模型。Planner 将请求拆分为搜索、推理、生成等并行任务，Agent 在 Docker 沙箱中执行代码并经审批策略控制，内置 Deep Research、23 个工具、MCP 目录与可导出 PDF/DOCX 的报告。服务端运行于 Linux/macOS/WSL2，依赖 PostgreSQL、Redis 与 Docker，另提供桌面端与 CLI 做本地执行。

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

- Planner 将请求拆分为多任务并按能力路由到不同模型
- Agent 运行时：Docker 沙箱执行、审批策略、子 Agent 并行、任务持久化
- 通过 LiteLLM 网关支持 vLLM/Ollama/OpenAI 兼容端点与 BYOK（AES-256-GCM 加密）
- MCP 服务器目录与 Claude Code 风格插件/技能适配

## 适用场景

- 在自有基础设施上编排多个本地模型完成研究与生成任务
- 给 Agent 下达多步目标并在沙箱中执行代码
- 接入 MCP 服务与自定义技能扩展 AI 工作区

## 场景标签

`多智能体` `AI 助手` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L42: Most self-hosted AI interfaces help you **talk to a model**. OpenMake is designed to **coordinate models, tools, an
> L46: |Ollama / vLLM|Run models|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-15", "2026-12-17", "2026-12-23"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-24 44 → 2026-12-23 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e5b9898eb4bd` · [字段定义](../../DATASET.md)*
