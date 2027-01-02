# MGdaasLab/WHartOnto

⭐ 10 · Java · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/MGdaasLab/WHartOnto) · [官网](https://whartonto.mgdaas.com) · 组织维护 · 中文 README

**企业业务本体平台，让 AI Agent 安全接入组织数据与操作**

将企业实体关系、业务规则约束和状态变更操作统一建模为本体层（Ontology Layer），通过内置 MCP Server（48 个工具、OAuth 2.1/PKCE/PAT）与 7 个领域 Agent Skills 暴露给 Claude Code、Cursor 等客户端。提供 Git 式本体版本控制（分支、diff 提案、评审发布）、数据库到 OpenSearch 的 Funnel 水合、360° 多跳关系图谱，以及带前置条件、回滚补偿和不可变审计日志的受管动作引擎。技术上为 Spring Boot API + React Web 控制台，Redis 会话、RBAC、数据标记，支持 Docker 快速启动与 Helm 生产部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP Server，48 个结构化工具，OAuth 2.1 + PKCE 零外部 IdP
- Git 式本体控制平面：分支、diff 提案、评审门、发布
- 受管动作引擎：前置条件、重试、回滚补偿、不可变审计日志
- 7 个领域 Agent Skills 教会 Agent 建模、接线、分析与运维

## 适用场景

- 供应商延迟发货时多跳追踪受影响的订单、库存与配送计划
- 让 AI Agent 在权限边界内安全执行冻结订单等业务动作
- 将多源数据库建模为统一对象图供人与 Agent 共同查询
- 企业内部接入 MCP 客户端做领域建模与数据分析

## 场景标签

`知识图谱` `数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15: WHartOnto models your enterprise entities and relationships (business semantics), validation constraints and access
> L37: - **Standards-Native MCP Server & Built-in OAuth 2.1**: Exposes 48 structured MCP tools in-process with a built-in 
> L5: **Open-Source Enterprise Business Ontology Platform · Integrate AI into Your Organization · Native to MCP**

## 星数曲线

```mermaid
xychart-beta
    title "MGdaasLab/WHartOnto 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 11
    line [5, 6, 7, 9, 10, 10]
```

2026-12-21 5 → 2027-01-02 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `32e51846ba65` · [字段定义](../../DATASET.md)*
