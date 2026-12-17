# heidsoft/itsm

⭐ 100 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/heidsoft/itsm) · [官网](https://cloudmesh.top) · 组织维护 · 中文 README

**面向国内企业的开源 ITSM 工单与 ITIL 流程平台**

以 Go + Next.js 构建的 IT 服务管理系统，覆盖 ITIL 事件、问题、变更、CMDB、SLA、服务目录与知识库，使用 BPMN 2.0 编排审批流程，支持 RBAC、审计日志与多租户隔离（private/SaaS/MSP 三种部署模式）。AI 定位为辅助功能：LLM Gateway 提供分诊、摘要与 RAG 检索，无模型时主流程可降级运行。异步操作采用事务 + outbox 模式。通过 Docker Compose 部署，依赖 PostgreSQL、Redis、MinIO，v1.6.x 处于生产加固阶段，部分模块标注为预览状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖事件/问题/变更/SLA/CMDB 等 ITIL 核心流程，BPMN 2.0 流程编排
- 多租户隔离、RBAC、审计日志与 outbox 可靠异步模式
- 内置 MCP Server 将 353 条命令暴露给 Claude Desktop 等 Agent 客户端
- 支持 Prometheus Alertmanager/PagerDuty 告警源接入与 Milvus/Qdrant/PGVector 向量存储

## 适用场景

- 企业 IT 服务台统一受理、分派和跟踪员工请求
- 通过 BPMN 配置审批与跨系统自动化流程
- 私有化或 MSP 模式下的多租户 IT 运维治理
- 让 Agent 通过 MCP 直接操作工单、事件等 ITSM 命令

## 场景标签

 · 领域:企业 IT 服务管理

## 证据(README 行号)

> L43: - **AI 是辅助不是替代**：分诊、摘要、知识检索可以用 AI，但必须能降级、有审计记录，不会绕过人工审批
> L5: 一个面向国内企业的开源 IT 服务管理系统，覆盖 ITIL 核心流程，支持 BPMN 工作流编排、CMDB、SLA、知识库和多租户。
> L70: |AI 辅助|预览|LLM Gateway、分诊、摘要、RAG|

## 星数曲线

```mermaid
xychart-beta
    title "heidsoft/itsm 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 83 --> 101
    line [84, 85, 86, 88, 87, 88, 89, 93, 94, 95, 97, 98, 100, 100]
```

2026-11-18 84 → 2026-12-17 100（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `23ea152eba41` · [字段定义](../../DATASET.md)*
