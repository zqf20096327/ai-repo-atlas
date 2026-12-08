# kubeshop/testkube

⭐ 1,688 · Go · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/kubeshop/testkube) · [官网](https://testkube.io) · 组织维护

**在 Kubernetes 集群中编排、执行与分析各类测试的平台**

Testkube 提供统一入口创建、编排、执行和分析 API、E2E、性能、安全等测试，测试可由手动、定时、CI/CD/GitOps 流水线、Kubernetes 事件或 REST API/MCP 触发；结果、工件与日志集中汇总用于排障与报告。开源 Runner（MIT 及部分 Testkube Community License 功能）可独立运行于用户 Kubernetes 集群，通过 Helm 或 CLI 安装；另有商业化 Control Plane 提供跨集群控制台与 AI 工作流生成等能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意测试工具/脚本在 Kubernetes 中规模化执行
- 支持 CI/CD、GitOps、定时、K8s 事件、REST API 与 MCP 等多种触发方式
- 测试结果、工件、日志与资源指标集中聚合
- 通过 Webhooks、REST API 或 MCP Server 与现有工具集成

## 适用场景

- 在 Kubernetes 集群中统一管理团队的功能与性能测试
- 在 CI/CD 或 GitOps 流水线中自动触发测试
- 集中查看多环境测试结果并排障

## 场景标签

 · 领域:软件测试/DevOps

## 证据(README 行号)

> L7: Testkube gives teams and AI agents one place to create, orchestrate, execute and analyze any test in their existing 
> L36: Open source (MIT, with some features under the Testkube Community License), runs standalone in your Kubernetes clus

## 星数曲线

```mermaid
xychart-beta
    title "kubeshop/testkube 星数(近 16 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1676 --> 1688
    line [1677, 1679, 1680, 1681, 1682, 1683, 1684, 1683, 1684, 1686, 1684, 1685, 1686, 1685, 1687, 1687]
```

2026-11-08 1,677 → 2026-12-08 1,687（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d125baeeea7c` · [字段定义](../../DATASET.md)*
