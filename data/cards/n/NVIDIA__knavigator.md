# NVIDIA/knavigator

⭐ 91 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/knavigator) · 组织维护

**面向 AI/ML 负载调度系统的 Kubernetes 测试与优化工具包**

Knavigator 用于在 Kubernetes 集群上分析、测试、对比和优化调度系统，聚焦 AI/ML 工作负载，覆盖测试、故障排查、基准测试、混沌工程、性能分析与优化。它通过 Kubernetes API 管理任务与操作对象，可用 KWOK 创建虚拟节点开展大规模实验；以命令行、HTTP 服务器或 Go 包三种方式运行，按顺序执行 YAML 工作流，任一任务失败即整次测试判定失败。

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

- 以 CLI、HTTP 服务器或 Go 包三种方式运行工作流
- 借助 KWOK 虚拟节点支持大规模低开销实验
- Helm 图表部署虚拟节点与 node-resource-exporter
- 采集调度性能与资源利用率指标并配合 Prometheus 展示

## 适用场景

- 对 Kubernetes 上的 AI/ML 批处理调度器做基准测试
- 在不运行真实负载的情况下模拟大规模集群实验
- 对调度系统进行混沌工程与故障排查

## 场景标签

 · 领域:云原生基础设施/调度测试

## 证据(README 行号)

> L10: Knavigator is a project designed to analyze, optimize, and compare scheduling systems, with a focus on AI/ML worklo
> L14: Knavigator interfaces with Kubernetes clusters to manage tasks such as manipulating Kubernetes objects as well as e
> L27: - **Scheduling Framework**: cloud-native job scheduling system for batch, HPC, AI/ML, and similar applications in a

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/knavigator 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-30", "2026-12-05"]
    y-axis "stars" 81 --> 92
    line [83, 84, 82, 86, 87, 88, 90, 91]
```

2026-11-01 83 → 2026-12-05 91（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7d1b95d467b2` · [字段定义](../../DATASET.md)*
