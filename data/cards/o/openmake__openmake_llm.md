# openmake/openmake_llm

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作台：协调多模型、agent 与 MCP 工具执行任务**

OpenMake 是一个自托管的 AI 工作区与 agent 运行时：Planner 将用户请求拆分为搜索、推理、图像生成等任务，路由到按角色/能力分配的模型，经 LiteLLM 网关访问 vLLM、Ollama 或任意 OpenAI 兼容端点，并支持 BYOK（AES-256-GCM 加密密钥）。agent 任务在 Docker 沙箱中执行代码与浏览，带审批策略与检查点持久化；提供 Deep Research 引用报告、23 个内置工具、MCP 目录、导出 PDF/DOCX，以及 OpenAI 兼容 API 与 Discord bot。单机架构：应用跑在 PM2，PostgreSQL/Redis/沙箱跑在 Docker。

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

- Planner 将单请求拆分为多模型任务并汇总答案
- 模型按角色（agent/judge/planner 等）与能力（视觉/语音/图像）分配
- agent 沙箱执行代码，带审批策略与可恢复任务状态
- MCP 目录、Claude Code 式插件适配与 Deep Research 引用报告

## 适用场景

- 在自有基础设施上用本地开源模型搭建多模型工作台
- 给 agent 下达多步目标，自动浏览、写代码并产出文件
- 跨多个搜索源生成带引用的深度研究报告
- 通过 OpenAI 兼容 API 或 Discord bot 接入自托管模型服务

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L42: Most self-hosted AI interfaces help you **talk to a model**. OpenMake is designed to **coordinate models, tools, an
> L50: |**OpenMake**|**Orchestrate models, agents, and tools for general AI work**|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-25", "2026-12-02"]
    y-axis "stars" 42 --> 46
    line [44, 43, 44, 43, 44, 45, 44, 45, 45]
```

2026-10-30 44 → 2026-12-02 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `345b854e204c` · [字段定义](../../DATASET.md)*
