# openmake/openmake_llm

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/openmake/openmake_llm) · [官网](https://openmake.cc/en/) · 组织维护

**自托管 AI 工作区：编排本地/开放权重模型、agent 与工具协同完成任务**

自托管的 AI 工作区与 agent 运行时，通过 LiteLLM 网关接入 vLLM、Ollama 或任意 OpenAI 兼容端点，支持 BYOK 密钥加密存储。核心机制包括 Planner 将请求拆分为多模型能力任务（文本/视觉/图像/语音）、多回合 agent 任务（Docker 沙箱执行代码、审批策略、子 agent 并行）、Deep Research 引用报告（导出 PDF/DOCX）、23 个内置工具与 MCP 服务器目录。依赖 PostgreSQL、Redis，单机 PM2 + Docker 部署，提供一键安装脚本。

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

- Planner 按角色与能力路由多模型（agent/judge/research 等 7 种角色）
- agent 运行时：Docker 沙箱代码执行、审批收件箱、断点恢复、并行子 agent
- Deep Research 并行检索并生成带引用报告，可导出 PDF/DOCX
- MCP 服务器目录与 Claude Code 约定的插件/技能适配

## 适用场景

- 在自己的服务器上编排本地模型、搜索与 agent 完成多步任务
- 为不同能力（视觉/图像/语音/代码）分配不同模型并对比效果
- 生成带引用来源的深度研究报告并导出文档
- 通过 MCP 和插件接入外部服务，扩展 agent 工具集

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Open-source AI workspace and agent runtime for local, open-weight, and OpenAI-compatible models.
> L5:  OpenMake orchestrates specialized models, agents, MCP tools, research, and sandboxed execution
> L50: |**OpenMake**|**Orchestrate models, agents, and tools for general AI work**|

## 星数曲线

```mermaid
xychart-beta
    title "openmake/openmake_llm 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-15", "2026-12-17", "2026-12-22"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-23 44 → 2026-12-22 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9e2bd377a9ac` · [字段定义](../../DATASET.md)*
