# heidsoft/itsm

⭐ 100 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/heidsoft/itsm) · [官网](https://cloudmesh.top) · 组织维护 · 中文 README

**面向国内企业的开源 ITIL 流程与工单管理系统**

基于 Go + Next.js 的 IT 服务管理系统，覆盖 ITIL 事件、问题、变更、SLA、CMDB 与知识库，用 BPMN 2.0 做审批与流程编排，支持多租户隔离与审计追踪。AI 部分定位为辅助（分诊、摘要、RAG 知识检索），要求可降级并留审计记录，不绕过人工审批；无可用模型时 ITIL 主流程照常运行。提供 docker-compose 开发与生产编排，交付连接器、市场扩展与 MCP server 接入。v1.6.x 处于生产加固阶段，部分模块标注为预览。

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

- 覆盖 ITIL 事件/问题/变更/SLA/CMDB/知识库流程，BPMN 2.0 做唯一审批编排
- 支持阿里云/腾讯云/AWS/火山引擎/K8s 五类云资源自动发现（预览）
- MCP server 暴露 353 条命令供 Claude Desktop 等 Agent 客户端操作 ITSM
- 向量存储支持 Milvus、Qdrant、PGVector，未配置时回退内存关键词检索

## 适用场景

- IT 服务台统一受理、分派和跟踪员工请求
- 私有化部署多租户 ITSM，做事件与变更闭环管理
- 通过 BPMN 配置审批和跨系统流程自动化
- 让 Agent 通过 MCP 直接操作工单与配置项

## 场景标签

`RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L45: - **AI 是辅助不是替代**：分诊、摘要、知识检索可以用 AI，但必须能降级、有审计记录，不会绕过人工审批
> L220: 没有可用模型时，ITIL 主流程应保持运行；AI 能力必须按配置降级。
> L372: |AI/RAG|LLM Gateway、pgvector、OpenAI/兼容接口、Ollama 可选|

## 星数曲线

```mermaid
xychart-beta
    title "heidsoft/itsm 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-22"]
    y-axis "stars" 86 --> 101
    line [88, 87, 88, 89, 93, 94, 95, 97, 98, 100, 100]
```

2026-11-23 88 → 2026-12-22 100（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c2307bc9c8b8` · [字段定义](../../DATASET.md)*
