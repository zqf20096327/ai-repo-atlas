# NVIDIA/knavigator

⭐ 90 · Go · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/NVIDIA/knavigator) · 组织维护

**面向平台与调度开发者的 Kubernetes AI/ML 调度测试工具集**

Knavigator 是一个用于分析、优化和比较 Kubernetes 上调度系统的工具包，聚焦 AI/ML 工作负载场景，覆盖测试、故障排查、基准测试、混沌工程与性能分析。它通过 Kubernetes API 操作集群对象、执行 PromQL 查询，支持以 CLI、HTTP 服务器或 Go 包三种形态运行；工作流按 YAML 定义、任务顺序执行且前序失败即整体失败；借助 KWOK 创建虚拟节点以低成本支撑大规模实验，并通过 Helm charts 部署集群内组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 CLI、HTTP 服务器（POST /workflow）或 Go 包三种方式运行工作流
- 利用 KWOK 创建虚拟节点，低成本模拟大规模集群实验
- 提供 Helm charts 部署 virtual-nodes 与 node-resource-exporter，输出 Prometheus 指标
- 任务顺序执行，任一失败即整体标记失败并报告结果

## 适用场景

- 对 Kubernetes 上的 AI/ML 调度器做基准测试与对比
- 在不运行真实用户负载的情况下进行大规模调度实验
- 对调度系统做混沌工程与故障排查
- 采集调度性能与资源利用率的指标并接入仪表盘

## 场景标签

 · 领域:云原生基础设施/调度测试

## 证据(README 行号)

> L10: Knavigator is a project designed to analyze, optimize, and compare scheduling systems, with a focus on AI/ML worklo
> L14: Knavigator interfaces with Kubernetes clusters to manage tasks such as manipulating with Kubernetes objects, evalua

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/knavigator 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 81 --> 91
    line [82, 83, 84, 82, 86, 87, 88, 90, 90]
```

2026-10-28 82 → 2026-12-01 90（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ab21fc515475` · [字段定义](../../DATASET.md)*
