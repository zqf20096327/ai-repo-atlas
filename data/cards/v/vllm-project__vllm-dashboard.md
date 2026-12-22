# vllm-project/vllm-dashboard

⭐ 22 · TypeScript · 推送 2026-12-11 · [GitHub](https://github.com/vllm-project/vllm-dashboard) · [官网](https://vllm-ci-dashboard.vercel.app) · 组织维护

**面向 agent 的 vLLM CI 观测仪表盘，展示构建/队列/成本/性能**

基于 Next.js 的仪表盘，观测 vLLM 项目的 Buildkite CI：覆盖构建通过率、任务运行时长、队列深度、agent 容量、基础设施成本与性能基准趋势，页面包括 Builds/Jobs/Alerts/Tests/Platform Scope/Queue/Cost/Performance/Compare/Triage 等。数据来源轮询 Buildkite GraphQL/REST API、GitHub API、Databricks SQL Warehouse 与 Postgres（Supabase）。README 声明面向 agent 读取，提供 agents.md 中的 CLI、JSON API 与 OpenAPI 契约，仪表盘读取无需浏览器或客户端凭据。本地开发需填写大量环境变量（Buildkite/GitHub/Slack/Databricks 等 token）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Queue 页提供实时队列深度、等待构建与 Slack 队列告警
- Cost 页按 AWS 按需价格计算每个队列的算时与美元成本
- 提供只读 CLI、紧凑 JSON API 与 OpenAPI 契约供 agent 调用
- Platform Scope 页将 GPU 任务按 NVIDIA/AMD ROCm 平台分类

## 适用场景

- 查看 vLLM CI 流水线的构建状态与任务失败历史
- 监控 CI agent 队列深度并在积压时收到告警
- 跟踪性能基准趋势与版本间的性能/评估对比

## 场景标签

 · 领域:开发者工具/CI 可观测性

## 证据(README 行号)

> L3: A Next.js dashboard for observing vLLM's Buildkite CI: build status, job runtimes, queue depth, agent capacity, infr
> L38: - **Triage** (maintainers only, behind `TRIAGE_ENABLED` and GitHub sign-in) —
> L46: - **Frontend / API**: Next.js (App Router) on Vercel.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-dashboard 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-23 21 → 2026-12-22 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7a8b7ad46be7` · [字段定义](../../DATASET.md)*
