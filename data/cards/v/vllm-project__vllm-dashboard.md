# vllm-project/vllm-dashboard

⭐ 23 · Python · 推送 2026-12-26 · [GitHub](https://github.com/vllm-project/vllm-dashboard) · [官网](https://vllm-ci-dashboard.vercel.app) · 组织维护

**面向 AI Agent 与维护者的 vLLM CI 观测仪表盘**

Next.js 构建的仪表盘，读取 vLLM 项目 Buildkite CI 数据，展示构建状态、任务耗时、队列深度、agent 容量、基础设施成本与性能基准趋势；提供 Builds/Jobs/Alerts/Queue/Cost 等页面与 Slack 告警。README 明确声明面向 Agent 读者，指向 ci.vllm.ai/agents.md 提供只读 CLI、JSON API 与 OpenAPI 契约。部署依赖 Vercel、Databricks SQL Warehouse、Postgres(Supabase)、Buildkite 与 GitHub API 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 Agent 的专用文档入口（agents.md、JSON API、OpenAPI 契约）
- 覆盖构建、失败任务、队列深度、成本、性能基准等多维 CI 数据页面
- 基于 Buildkite GraphQL/REST API、GitHub API、Databricks 仓库的数据轮询
- 维护者专用的 Triage 分诊面板与个人路由规则

## 适用场景

- 用 Agent 通过 JSON API 查询 vLLM CI 构建与队列状态
- 观察 GPU 队列积压并接收 Slack 告警
- 跟踪 NVIDIA/ROCm 平台测试覆盖差异
- 查看 vLLM 性能基准与评估指标的趋势对比

## 场景标签

 · 领域:开发者工具/CI 可观测性

## 证据(README 行号)

> L3: A Next.js dashboard for observing vLLM's Buildkite CI: build status, job runtimes, queue depth, agent capacity, infr
> L10: Point agents to **ci.vllm.ai/agents.md** for the

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-dashboard 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-02 21 → 2027-01-01 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4eeacf6756c9` · [字段定义](../../DATASET.md)*
