# RhinoLink-Tech/data-fabric

⭐ 58 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/RhinoLink-Tech/data-fabric) · [官网](https://datafabric.semovix.com) · 组织维护 · 中文 README

**给 AI agent 提供只读数据访问的自托管网关**

自托管网关，将数据库、数仓与文件接入统一入口，agent 或应用通过 MCP 或 REST 获得各自的只读权限，数据库凭据保留在网关侧。网关校验身份、数据源访问与只读 SQL，返回前执行表/行/列级策略，支持临时授权与撤销，审计事件记录允许与拒绝的请求。内置 MySQL、PostgreSQL 驱动，跨源 join 需外接 Trino 等联邦引擎。提供 Docker Compose 部署、SQLite 示例配置与多租户隔离演示，无需模型 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 与 REST 两种接入方式，按 agent/app 分配只读权限
- 表、行、列级权限控制与临时授权/撤销
- 审计事件追踪允许与拒绝的请求
- 内置 MySQL、PostgreSQL 驱动，数据库凭据留在网关侧

## 适用场景

- 让多个 agent 以不同权限安全读取公司数据库
- 为自研应用提供只读 SQL 查询入口
- 演示和验证多租户下的数据访问隔离

## 场景标签

 · 领域:数据基础设施/AI agent 数据接入

## 证据(README 行号)

> L1: # Data Fabric · Read-only data access for AI agents
> L3: Connect databases, warehouses and files to one self-hosted gateway. Give each agent or app its own read permissions 
> L71: The gateway checks identity, source access and read-only SQL, then enforces configured policies before returning re

## 星数曲线

```mermaid
xychart-beta
    title "RhinoLink-Tech/data-fabric 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 55 --> 59
    line [56, 58, 58]
```

2026-12-31 56 → 2027-01-02 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2feac9631efb` · [字段定义](../../DATASET.md)*
