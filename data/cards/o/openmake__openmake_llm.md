# openmake/openmake_llm

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地模型、Agent 与工具执行任务**

OpenMake 是一个自托管的 AI 工作区与 agent 运行时，通过 Planner 将用户请求拆分为检索、推理、图像生成等子任务并路由到按角色/能力分配的模型，最终由聊天模型综合结果作答。模型后端由 LiteLLM 网关统一，支持 vLLM、Ollama 或任意 OpenAI 兼容端点及 BYOK。Agent 具备多轮工具调用、审批门控、Docker 沙箱代码执行与检查点恢复。安装脚本部署全栈（PostgreSQL、Redis、SearXNG、沙箱镜像），单主机架构，应用运行在 PM2 下，依赖 Node.js 26 与 Docker。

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

- Planner 将一个请求拆分为多模型并行子任务，按模型角色（agent/judge/planner 等）与能力分配模型
- Agent 运行时：多轮工具调用、审批策略、Docker 沙箱执行、子 Agent 并行、检查点与重启恢复
- Deep Research 并行检索多来源并生成带引用的 PDF/DOCX 报告；23 个内置工具与 MCP 服务器目录
- 提供 OpenAI 兼容 API、Discord bot、OpenMake Code 桌面/CLI 本地执行

## 适用场景

- 在自有服务器上用本地模型搭建多人 AI 工作区
- 让 Agent 在沙箱中执行代码、浏览网页并交付 Excel/PDF 成果
- 跨多个搜索源做深度研究并导出带引用的报告
- 为不同能力（视觉/语音/图像/代码）分别指定模型并统一编排

## 场景标签

`模型网关` `多智能体` `AI 助手` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L42: Most self-hosted AI interfaces help you **talk to a model**. OpenMake is designed to **coordinate models, tools, an
> L180: |LLM|vLLM, LiteLLM gateway, `openai` SDK|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-25", "2026-12-07"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 44, 45, 45]
```

2026-11-07 43 → 2026-12-07 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bfd9d0a0448d` · [字段定义](../../DATASET.md)*
