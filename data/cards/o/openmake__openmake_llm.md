# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地模型、Agent 与工具协作**

OpenMake 是一个自托管的 AI 工作区与 Agent 运行时，通过 LiteLLM 网关接入本地 vLLM、Ollama 或任意 OpenAI 兼容端点。Planner 将请求拆分为多任务，按模型角色与能力分配路由，Agent 在 Docker 沙箱中执行代码、浏览网页，支持审批流程、子 Agent 并行与 MCP 工具目录。输出含引用报告、artifacts、HTML/PDF/DOCX 导出。单主机架构基于 Node.js、PostgreSQL、Redis 与 PM2，提供一键安装脚本。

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

- 按角色（agent/research/planner 等）与能力（视觉/语音/图像）分配不同模型
- Agent 在隔离 Docker 沙箱执行代码，带审批策略与持久化任务恢复
- Deep Research 并行检索生成带引用报告，可导出 PDF/DOCX
- MCP 服务器目录安装，每个 stdio 服务器可运行于独立降权容器

## 适用场景

- 在自己的服务器上用本地模型搭建多模型协作的 AI 工作区
- 给 Agent 下达多步任务，在沙箱中安全执行代码与文件操作
- 跨多个搜索源做深度研究并导出带引用的报告

## 场景标签

`模型网关` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L5:  OpenMake orchestrates specialized models, agents, MCP tools, research, and sandboxed execution
> L50: |**OpenMake**|**Orchestrate models, agents, and tools for general AI work**|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-17", "2026-12-25"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-26 45 → 2026-12-25 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c4c05650f373` · [字段定义](../../DATASET.md)*
