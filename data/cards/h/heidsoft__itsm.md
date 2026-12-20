# heidsoft/itsm

⭐ 100 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/heidsoft/itsm) · [官网](https://cloudmesh.top) · 组织维护 · 中文 README

**给国内企业提供覆盖 ITIL 流程的开源 ITSM 平台**

Go + Next.js 构建的 IT 服务管理系统，覆盖工单、事件、问题、变更、SLA、CMDB、知识库与多租户隔离，流程编排采用 BPMN 2.0 标准，异步操作使用事务 + outbox 模式。AI 能力定位为辅助：LLM Gateway 提供分诊、摘要与 RAG 知识检索，无可用模型时主流程按配置降级运行。通过 Docker Compose 私有化部署，界面中文优先，各模块按「可用/预览」标注成熟度。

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

- 覆盖 ITIL 事件/问题/变更/SLA/CMDB 全流程与 BPMN 2.0 工作流编排
- LLM Gateway 提供 AI 分诊、摘要与 RAG，支持降级与审计记录
- CMDB 云发现支持阿里云/腾讯云/AWS/火山引擎/K8s 资源自动发现
- 内置 MCP server，把 353 条命令暴露给 Claude Desktop 等 Agent 客户端

## 适用场景

- 企业 IT 服务台统一受理和跟踪员工请求
- 运维团队做事件、变更、SLA 闭环管理
- 私有化或 MSP 模式下多租户 IT 服务管理
- 通过 Claude Desktop 等 Agent 直接操作 ITSM 命令

## 场景标签

`工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L45: - **AI 是辅助不是替代**：分诊、摘要、知识检索可以用 AI，但必须能降级、有审计记录，不会绕过人工审批
> L5: 一个面向国内企业的开源 IT 服务管理系统，覆盖 ITIL 核心流程，支持 BPMN 工作流编排、CMDB、SLA、知识库和多租户。

## 星数曲线

```mermaid
xychart-beta
    title "heidsoft/itsm 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 85 --> 101
    line [86, 88, 87, 88, 89, 93, 94, 95, 97, 98, 100, 100]
```

2026-11-21 86 → 2026-12-20 100（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f8a7032fffd7` · [字段定义](../../DATASET.md)*
