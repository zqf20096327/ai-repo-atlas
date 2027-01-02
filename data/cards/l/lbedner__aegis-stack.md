# lbedner/aegis-stack

⭐ 154 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lbedner/aegis-stack) · [官网](https://aegis-stack.io) · 个人维护

**FastAPI 全栈应用生成器：组件可选，含 AI 服务与控制面**

基于 Copier 模板的全栈 Python 应用生成器，一条命令产出含 API、worker、调度器、数据库、认证的可运行 FastAPI 应用。组件（数据库、缓存、worker、可观测性等）与业务服务（AI、支付、邮件、会议等）可后增后删，改动以合并方式保留用户编辑。附带 Overseer 控制面展示应用实时状态，Illiana 可基于该状态回答问题与审查 PR；部署面向自有 VPS，经 rsync 与 Docker 完成。AI 服务通过 PydanticAI/LangChain 接入 7 家供应商，推理组件支持 Ollama/llama.cpp 本地模型。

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

- uvx 一条命令生成完整可运行的 FastAPI 应用栈
- 组件与服务可随时增删，用户编辑以合并方式保留
- Overseer 控制面展示系统实时状态，并经 MCP 暴露给 agent
- 推理组件支持 Ollama、llama.cpp 本地模型，语音经 Kokoro/speaches

## 适用场景

- 快速生成带认证、支付、数据库的 SaaS MVP
- 搭建调用本地 Ollama 模型的 AI 应用
- 生成带 MCP 服务器的垂直领域应用
- 在自己的 Hetzner/DigitalOcean VPS 上部署并备份 FastAPI 服务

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
    x-axis ["2026-12-04", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 149 --> 155
    line [150, 151, 152, 153, 154, 154]
```

2026-12-04 150 → 2027-01-02 154（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c131705e1734` · [字段定义](../../DATASET.md)*
