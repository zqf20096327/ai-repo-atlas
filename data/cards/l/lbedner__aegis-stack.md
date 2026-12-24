# lbedner/aegis-stack

⭐ 152 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lbedner/aegis-stack) · [官网](https://aegis-stack.io) · 个人维护

**生成带控制平面的 FastAPI 全栈应用的项目脚手架**

基于 Copier 模板的 Python 全栈项目生成器：一条命令生成完整 FastAPI 应用，组件（数据库、worker、调度器、缓存、存储等）与服务（AI、认证、支付等）可后续增删且改动以合并方式处理。附带 Twin 控制平面：从代码与运行状态建模应用，Overseer 仪表盘实时展示，MCP 面向 agent 暴露同一数据，CI 校验变更是否符合规则。支持 Docker Compose 部署到自有 VPS，CLI 支持 9 种语言。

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

- uvx 一条命令生成交互式引导的 FastAPI 应用
- 组件/服务可后续以合并方式增删
- Twin 控制平面：Overseer 仪表盘 + MCP 暴露 + CI 规则校验
- AI 服务支持 PydanticAI / LangChain 跨 7 个 provider

## 适用场景

- 快速生成带认证与支付的 SaaS MVP
- 生成含 MCP server 或本地推理的应用骨架
- 在自有 Hetzner/DigitalOcean 账户上一键部署并保留数据控制权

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 145 --> 153
    line [146, 148, 149, 150, 151, 152]
```

2026-11-25 146 → 2026-12-24 152（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c3e67d49cccd` · [字段定义](../../DATASET.md)*
