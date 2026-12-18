# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护 · 中文 README

**自托管 AI 工作区：编排本地模型、Agent 与 MCP 工具**

开源、可自托管的 AI 工作区与 agent 运行时，通过 LiteLLM 网关接入 vLLM、Ollama 或任意 OpenAI 兼容端点。Planner 将单条请求拆分为搜索、推理、图像生成等任务并路由到按能力分配的模型，合成最终带引用的回答。Agent 运行时支持多轮工具调用、审批策略、Docker 沙箱执行、并行子代理与任务恢复；内置 Deep Research（并行子主题搜索并生成可导出 PDF/DOCX 的引用报告）、23 个内置工具、MCP 目录、Claude Code 风格插件/技能适配、OpenAI 兼容 API 与 Discord bot。单机部署：应用跑在 PM2，PostgreSQL、Redis 与沙箱跑在 Docker。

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

- Planner 按 role/capability 将请求拆分并路由到多模型（agent/judge/research/planner 等 7 个角色）
- Agent 运行时：审批收件箱、Docker 沙箱代码执行、并行子代理、持久任务与恢复
- Deep Research 生成带引用报告，导出 HTML/PDF/DOCX
- BYOK：密钥 AES-256-GCM 加密，支持本地 vLLM/Ollama 或任意 OpenAI 兼容端点

## 适用场景

- 在自有服务器上用本地/开源模型搭一个多模型协作工作区
- 让 Agent 在沙箱里执行多步任务并按审批策略放行风险步骤
- 跨多个搜索源做深度研究并导出带引用的报告
- 通过 MCP 接入外部服务并安装 Claude Code 风格的技能插件

## 场景标签

`模型网关` `多智能体` `AI 助手` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L5:  OpenMake orchestrates specialized models, agents, MCP tools, research, and sandboxed execution
> L50: |**OpenMake**|**Orchestrate models, agents, and tools for general AI work**|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-19 44 → 2026-12-18 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8d1d17e062e1` · [字段定义](../../DATASET.md)*
