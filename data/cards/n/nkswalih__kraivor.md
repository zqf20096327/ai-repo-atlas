# nkswalih/kraivor

⭐ 53 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/nkswalih/kraivor) · 组织维护

**面向工程团队的代码库分析与多 Agent 协作统一工作台**

将仓库分析器、多 Agent AI 系统与开发者生产力平台整合到一个需登录的工作区：对代码库做结构分析并生成生产就绪评分与整改报告；多个专用 Agent（架构、安全、性能、代码生成）通过 RAG 管道共享上下文并协作；另提供笔记、看板、实时协作等功能。采用服务导向架构，API 网关为 Nginx，服务间经 Kafka 异步通信。需 Docker Compose、Python 3.14+、Node.js 24+、PostgreSQL 15+、Redis 7+、Kafka 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多专用 Agent 经 RAG 管道共享上下文协作分析代码库
- 生成 Production Readiness 评分与按优先级排序的整改报告
- 服务导向架构：API 网关 + Kafka 异步 + Docker/Kubernetes 部署
- 内置笔记、看板、实时协作的生产力平台

## 适用场景

- 对团队仓库做结构化分析并获取整改报告
- 让多个 AI Agent 协作审查架构、安全与性能
- 在统一工作区管理任务、笔记并实时协作

## 场景标签

`多智能体` `RAG` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L15:  Kraivor is a unified developer intelligence platform that combines a Repository Analyzer , Agentic AI System , and
> L39: Specialized agents — architecture, security, performance, codegen — sharing context via a RAG pipeline, collaborati
> L127: - Docker & Docker Compose

## 星数曲线

```mermaid
xychart-beta
    title "nkswalih/kraivor 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30"]
    y-axis "stars" 48 --> 54
    line [49, 51, 49, 52, 53, 52, 53, 53]
```

2026-10-28 49 → 2026-11-30 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f3d46f6f3670` · [字段定义](../../DATASET.md)*
