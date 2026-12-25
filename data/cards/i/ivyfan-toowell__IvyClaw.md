# ivyfan-toowell/IvyClaw

⭐ 19 · Python · 推送 2026-11-19 · [GitHub](https://github.com/ivyfan-toowell/IvyClaw) · 个人维护 · 中文 README

**面向软件研发任务的多智能体 AI Agent 工程系统**

基于 DeepAgents/LangGraph 构建的软件研发智能体系统，以 Planner/Researcher/Coder/Tester/Reviewer 五角色分工执行任务规划、检索、编码、测试与审查。技术栈为 Python、FastAPI、PostgreSQL、Redis、ARQ，代码在 Docker/Daytona 沙箱中隔离执行；提供网关鉴权、多租户、限流、HITL 审批、异步任务及 LangSmith/Prometheus/Grafana 可观测能力。通过 uv 安装依赖，支持本地启动与 Docker Compose 生产部署；README 声明主要定位为 AI Agent 工程化实践、学习与研究，生产使用需完善认证与安全配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五角色多智能体协作完成研发任务（L24）
- 按角色与任务复杂度做模型路由，统一 LLM Router 解耦模型供应商（L25、L130）
- Docker/Daytona 沙箱隔离执行生成代码，带资源限制与 HITL 审批（L27、L170、L199）
- CLI/Web API/飞书 WebSocket/Webhook 多渠道统一接入（L31、L218-L222）

## 适用场景

- 将需求拆解为规划、编码、测试、审查的自动化研发流程
- 为多智能体系统补齐网关治理、持久化与可观测的生产基础能力
- 通过飞书或 Webhook 把 Agent 接入现有工作渠道
- 作为 AI Agent 工程化实践与学习的参考实现

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: IvyClaw 是一个基于 **DeepAgents / LangGraph** 构建的软件研发智能体系统。
> L10: 项目围绕 AI Agent 的工程化落地，实现了多智能体协作、工具调用、代码沙箱、状态持久化、异步任务、Human-in-the-Loop、多渠道接入、网关鉴权、可观测与生产部署等能力。
> L130: 模型由统一的 LLM Router 管理，使 Agent 与具体模型供应商解耦，并支持 OpenAI Compatible API。

## 星数曲线

```mermaid
xychart-beta
    title "ivyfan-toowell/IvyClaw 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-23", "2026-12-25"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-26 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f020c802e6b1` · [字段定义](../../DATASET.md)*
