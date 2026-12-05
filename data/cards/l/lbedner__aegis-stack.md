# lbedner/aegis-stack

⭐ 150 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/lbedner/aegis-stack) · [官网](https://aegis-stack.io) · 个人维护

**生成完整 FastAPI 应用的项目脚手架与控制平面工具**

基于 Copier 模板的 Python 全栈项目生成器：一条命令产出带 API、worker、调度器、数据库、认证的可运行 FastAPI 应用，组件（数据库/缓存/MCP/可观测性等）与业务服务（AI/支付/会议等）可后加后删并自动合并用户修改。生成后配套 Twin 控制平面：Overseer 展示实时系统状态，Illiana 以对话与图表解读系统，CI 校验变更，部署走自有 VPS 的 rsync+Docker。CLI 支持 9 种语言。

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

- uvx 一条命令生成可运行的 FastAPI 全栈应用（API/worker/scheduler/数据库/auth/AI）
- 组件与服务可选可增删，用户修改被合并不覆盖
- Overseer 控制平面展示系统实时状态，同一数据经 MCP 暴露给 agent
- 可选 Inference 组件接 Ollama/llama.cpp 本地模型，AI 服务覆盖 PydanticAI/LangChain 7 家提供商

## 适用场景

- 快速生成带认证、支付、数据库的 SaaS MVP
- 生成接 Ollama 本地模型的 AI 应用
- 在自己的 Hetzner/DigitalOcean VPS 上一键部署并备份回滚

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: Aegis Stack gives you a complete FastAPI app, wired and running: API, workers, scheduler, database, auth and AI, wi
> L103: **Components** are infrastructure pieces (database, workers, scheduler, cache). **Services** are business capabili
> L144: |**AI**|Conversational agents, RAG, model catalog, TTS and STT (PydanticAI / LangChain across 7 providers)|Optiona

## 星数曲线

```mermaid
xychart-beta
    title "lbedner/aegis-stack 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 144 --> 151
    line [145, 146, 148, 149, 150, 150]
```

2026-11-02 145 → 2026-12-05 150（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3a6c057d3b0a` · [字段定义](../../DATASET.md)*
