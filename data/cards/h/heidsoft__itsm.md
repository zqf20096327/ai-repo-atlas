# heidsoft/itsm

⭐ 93 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/heidsoft/itsm) · [官网](https://cloudmesh.top) · 组织维护 · 中文 README

**面向国内企业的开源 AI 辅助 ITSM 平台，覆盖 ITIL 核心流程**

以 Go + Next.js 构建的 IT 服务管理系统，覆盖工单、事件、问题、变更、SLA、CMDB 与知识库，用 BPMN 2.0 做审批与工作流编排，支持多租户隔离与审计追踪。AI 部分定位为辅助：LLM Gateway 提供分诊、摘要与 RAG 知识检索，无模型时按配置降级并保留人工审批；另提供 MCP server 将 353 条命令暴露给 Claude Desktop 等 Agent 客户端。异步操作采用事务 + outbox 模式。当前 v1.6.x 处于生产加固阶段，部分模块标注为预览状态。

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

- 覆盖 ITIL 事件/问题/变更/CMDB/SLA，BPMN 2.0 流程编排
- AI 辅助模块：LLM Gateway、分诊、摘要、RAG，可降级且有审计记录
- MCP server 将 353 条命令暴露给 Agent 客户端
- 支持私有化/SaaS/MSP 三种部署模式与多租户隔离

## 适用场景

- 企业 IT 服务台统一受理、分派和跟踪员工请求
- 运维侧做事件、CI、SLA、变更的闭环管理
- 通过 BPMN 配置审批与跨系统流程自动化
- 基于开放 API 做二次开发定制

## 场景标签

`工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L43: - **AI 是辅助不是替代**：分诊、摘要、知识检索可以用 AI，但必须能降级、有审计记录，不会绕过人工审批
> L5: 一个面向国内企业的开源 IT 服务管理系统，覆盖 ITIL 核心流程，支持 BPMN 工作流编排、CMDB、SLA、知识库和多租户。
> L70: |AI 辅助|预览|LLM Gateway、分诊、摘要、RAG|

## 星数曲线

```mermaid
xychart-beta
    title "heidsoft/itsm 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04"]
    y-axis "stars" 82 --> 94
    line [83, 84, 85, 86, 88, 87, 88, 89, 93]
```

2026-11-01 83 → 2026-12-04 93（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f75db200a674` · [字段定义](../../DATASET.md)*
