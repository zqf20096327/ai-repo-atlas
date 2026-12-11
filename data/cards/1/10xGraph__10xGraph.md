# 10xGraph/10xGraph

⭐ 31 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/10xGraph/10xGraph) · [官网](https://10xgraph.com) · 组织维护

**为团队提供自托管 AI agent 运行基础设施：状态、租户隔离与部署文件**

Python 编写的开源自托管基础设施核心库：以 StateGraph 构建多 agent 工作流，提供 Postgres+Redis 的持久化 checkpoint、基于已验证身份的租户列与行级安全、PgVectorStore 长期记忆、防重复执行工具、多 agent 模式、评估框架与 OpenTelemetry 追踪。配套 API 服务器与 TypeScript 客户端构成完整技术栈，可生成 Docker 与 Kubernetes 部署文件。面向需要租户隔离与审计合规的开发团队。限制：无托管服务、需 Python 3.12+、非代码方式无法使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PgCheckpointer 基于 Postgres+Redis 的持久化与版本化 CAS 写入
- 租户列与 Postgres 行级安全，身份来自 config["user"] 而非客户端输入
- Replay-safe tools：工具执行前查账本、执行后记录，防止恢复后重复执行
- 内置评估框架（LLM-as-judge、轨迹匹配、用户模拟）与生成 Docker/K8s 部署文件

## 适用场景

- 为多租户 SaaS 部署带隔离的 agent 后端
- 需要崩溃恢复不重复执行支付类工具的业务流程
- 准备 SOC 2 / ISO 27001 审计的团队搭建 AI 应用基础设施
- 用同一套图代码切换 OpenAI/Gemini/Claude 模型

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L13: 10xGraph is open-source, self-hosted infrastructure for AI applications. You write the agents, tools and tasks; 10x
> L15: This repository is the core library of that infrastructure (PyPI `10xgraph`, import `tenxgraph`). The API server is
> L19: - **Graph engine.** Build workflows as a `StateGraph` of nodes, tools and conditional edges, or start from prebuilt

## 星数曲线

```mermaid
xychart-beta
    title "10xGraph/10xGraph 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-21", "2026-11-30", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 31, 31]
```

2026-11-12 29 → 2026-12-11 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ecfa15535873` · [字段定义](../../DATASET.md)*
