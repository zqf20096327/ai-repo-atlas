# heidsoft/itsm

⭐ 88 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/heidsoft/itsm) · [官网](https://cloudmesh.top) · 组织维护 · 中文 README

**面向国内企业的开源 AI 辅助 ITSM 平台，覆盖 ITIL 核心流程**

以 Go + Next.js 构建的开源 IT 服务管理系统，覆盖 ITIL 事件/问题/变更/SLA/CMDB/知识库，使用 BPMN 2.0 做审批与流程编排，支持多租户隔离、RBAC、审计日志与事务+outbox 可靠异步执行。AI 部分定位为辅助：LLM Gateway 提供分诊、摘要与 RAG 知识检索，可配置降级，不绕过人工审批。提供 Docker Compose 开发与生产部署路径，支持私有化、SaaS、MSP 三种模式，v1.6.x 处于生产加固阶段，部分模块标记为预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 ITIL 事件/问题/变更/SLA/CMDB 流程闭环，BPMN 2.0 审批编排
- AI 辅助模块：LLM Gateway、分诊、摘要、RAG，支持按配置降级
- MCP server 将 353 条命令暴露给 Claude Desktop 等 Agent 客户端
- 多租户隔离、RBAC、审计日志与事务+outbox 异步可靠性

## 适用场景

- IT 服务台统一受理、分派和跟踪员工请求
- 运维治理中事件、CI、SLA、问题、变更的闭环管理
- 私有化或 SaaS/MSP 模式下的多组织多租户服务
- 基于开放 API 与 Go + Next.js 做二次开发定制

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: 一个面向国内企业的开源 IT 服务管理系统，覆盖 ITIL 核心流程，支持 BPMN 工作流编排、CMDB、SLA、知识库和多租户。
> L43: - **AI 是辅助不是替代**：分诊、摘要、知识检索可以用 AI，但必须能降级、有审计记录，不会绕过人工审批
> L70: |AI 辅助|预览|LLM Gateway、分诊、摘要、RAG|

## 星数曲线

```mermaid
xychart-beta
    title "heidsoft/itsm 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 82 --> 89
    line [83, 84, 85, 86, 88, 87, 88, 88]
```

2026-10-27 83 → 2026-11-29 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8078fbe70fae` · [字段定义](../../DATASET.md)*
