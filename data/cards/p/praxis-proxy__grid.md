# praxis-proxy/grid

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/praxis-proxy/grid) · 组织维护

**跨 Kubernetes 集群连接推理服务提供方的路由控制面**

AGN 通过 Kubernetes operator 发现参与站点、跟踪推理提供方可用性，并经 SWIM 协议在 peer operator 间交换成员与状态，为网关发布路由 overlay（ConfigMap），网关据此为每个请求选择提供方。提供三种入门路径：本地单集群资格测试（kind）、既有集群 Helm 安装、外部 API 声明示例。当前为 technical preview，不提供模型部署或租户目录，站点需自备集群、凭据与网络连通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- operator 经 SWIM 与 peer 交换成员与提供方状态，网关从本地快照路由
- 提供 noMetrics/queueDepth/kvCachePressure 三种打分策略选择提供方池
- 工具发现经 MCP endpoint 探测 tools/list，模型发现基于提供方声明容量
- 提供 grid-gateway operand 与 praxis-gateway chart 两种网关形态

## 适用场景

- 在多个 Kubernetes 集群/云服务间统一管理推理提供方路由
- 为 AI 网关维护可热重载的本地路由快照
- 搭建单集群环境验证跨站点路由与提供方故障恢复行为

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: inference providers across Kubernetes clusters, cloud services, and external
> L5: APIs. Its operator discovers participating sites, tracks provider availability,
> L15: The operator watches Kubernetes custom resources and exchanges membership and

## 星数曲线

```mermaid
xychart-beta
    title "praxis-proxy/grid 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `94503212a14f` · [字段定义](../../DATASET.md)*
