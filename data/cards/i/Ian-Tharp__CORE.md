# Ian-Tharp/CORE

⭐ 17 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ian-Tharp/CORE) · 个人维护

**自托管多智能体 AI 编排平台，四支柱认知流水线**

模块化自托管 AI 编排平台，围绕 Comprehension、Orchestration、Reasoning、Evaluation 四个支柱组织：以 LangGraph 构建认知流水线，前有 Comprehension 校验能力与意图，后有 Evaluation 校验结果并回环重试。提供 Agent Factory（可配置个性与 MCP 工具绑定）、多智能体聊天 Commons、多视角审议框架，前端为 Angular+Electron 桌面 UI，经 Docker Compose 在本地硬件运行，默认以 LM Studio 为本地模型提供方。作者自述其对 AGI 的个人定义已被满足，属于作者观点而非系统声明的能力边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双校验器的审议循环：执行前验证能力存在性，执行后验证意图达成并回环重试
- Comprehension 基于 Capability Registry 与记忆摘要做接地理解
- Agent Factory 支持 MCP 工具绑定与多智能体实时聊天
- 多提供方聊天流：OpenAI、Anthropic 与本地模型（Ollama/LM Studio）

## 适用场景

- 自托管运行多智能体工作流与任务流水线
- 通过 MCP 接入外部工具并管理多个 AI agent
- 用本地模型（LM Studio/Ollama）搭建私有 AI 助手

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **CORE** is a modular, self-hosted AI orchestration platform built around four cognitive pillars: **Comprehension**,
> L63: - **Cognitive Pipeline** — LangGraph-based workflow: Comprehension → Orchestration → Reasoning → Evaluation
> L72: - **Self-Hosted** — Runs entirely on your hardware via Docker Compose

## 星数曲线

```mermaid
xychart-beta
    title "Ian-Tharp/CORE 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a3d32c1a283` · [字段定义](../../DATASET.md)*
