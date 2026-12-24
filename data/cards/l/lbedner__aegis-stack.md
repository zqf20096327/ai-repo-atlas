# lbedner/aegis-stack

⭐ 152 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lbedner/aegis-stack) · [官网](https://aegis-stack.io) · 个人维护

**生成带 AI 服务与控制平面的 FastAPI 全栈应用的脚手架**

基于 Copier 模板的 Python 项目生成器：一条 `uvx aegis-stack init` 命令产出完整运行的 FastAPI 应用，可按需组合数据库、worker、调度器、缓存、认证、支付等组件与服务，其中 AI 服务提供对话 agent、RAG、TTS/STT（PydanticAI/LangChain，7 家模型提供商），推理组件支持 Ollama/llama.cpp 本地模型。附带 Overseer 控制面板展示系统实时状态，支持部署到自有 Hetzner/DigitalOcean 账户的 VPS，组件增删采用合并而非覆盖的演进机制，面向 Python 开发者。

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

- 一条命令生成可运行的全栈 FastAPI 应用，组件可后续增删并自动合并改动
- 可选 AI 服务：对话 agent、RAG、模型目录、TTS/STT，跨 7 家提供商
- Inference 组件支持 Ollama、llama.cpp 等本地模型运行
- 内置 Overseer 控制面板与 MCP 接口，应用工具可暴露给 Claude Desktop/Claude Code

## 适用场景

- 快速生成带认证与计费的 SaaS MVP 项目骨架
- 搭建接入本地 Ollama 模型的 AI 应用
- 生成带 MCP server 的应用并把工具暴露给 agent 使用
- 生成后部署到自己的 Hetzner/DigitalOcean VPS

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: Aegis Stack gives you a complete FastAPI app, wired and running: API, workers, scheduler, database, auth and AI, wi
> L103: **Components** are infrastructure pieces (database, workers, scheduler, cache). **Services** are business capabili
> L126: |**Inference**|Local AI models via Ollama, llama.cpp or Splash, speech via Kokoro, hearing via speaches, embedding
> L144: |**AI**|Conversational agents, RAG, model catalog, TTS and STT (PydanticAI / LangChain across 7 providers)|Optiona

## 星数曲线

```mermaid
xychart-beta
    title "lbedner/aegis-stack 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 145 --> 153
    line [146, 148, 149, 150, 151, 152]
```

2026-11-25 146 → 2026-12-24 152（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2c258a817dc1` · [字段定义](../../DATASET.md)*
