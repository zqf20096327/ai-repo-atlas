# kubeflow/trainer

⭐ 2,316 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kubeflow/trainer) · [官网](https://trainer.kubeflow.org/en/latest/) · 组织维护

**在 Kubernetes 上做分布式模型训练与 LLM 微调的平台**

Kubeflow Trainer 是 Kubernetes 原生的分布式 AI 平台，提供 TrainJob 与 Runtimes API，覆盖 LLM 微调、超参数优化与多框架模型训练（PyTorch、MLX、HuggingFace、DeepSpeed、Megatron-LM、JAX、XGBoost）。通过 MPI 编排多节点多 GPU 任务，集成 Kueue/KAI Scheduler 调度与 JobSet/LeaderWorkerSet 编排组件，并提供零拷贝分布式数据缓存直传 GPU。AI 研究者通过 Python SDK 提交训练与微调任务；部署使用 Helm chart，项目当前处于 alpha 状态，Training Operator V1 将于 2027 年 6 月终止支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TrainJob/Runtimes API 支持 PyTorch、JAX、HuggingFace、Megatron-LM 等多框架
- MPI 编排多节点多 GPU 分布式训练任务
- 分布式数据缓存零拷贝流式传输数据至 GPU 节点
- Python SDK 提供 CustomTrainer/BuiltinTrainer 与本地 PyTorch 执行

## 适用场景

- 在 Kubernetes 集群上分布式微调 LLM
- 运行多节点多 GPU 的大规模训练作业
- 在混合 Kubernetes/Slurm 集群上调度 AI 训练负载

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L46: Kubeflow Trainer is a Kubernetes-native distributed AI platform for scalable large language model
> L50: Kubeflow Trainer brings MPI to Kubernetes, orchestrating multi-node, multi-GPU distributed
> L69: With the Kubeflow Python SDK, AI practitioners can effortlessly

## 星数曲线

```mermaid
xychart-beta
    title "kubeflow/trainer 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2290 --> 2318
    line [2292, 2293, 2294, 2296, 2299, 2301, 2302, 2305, 2307, 2306, 2307, 2308, 2310, 2311, 2312, 2315, 2316, 2316]
```

2026-11-27 2,292 → 2026-12-26 2,316（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9a33c4b1e8ba` · [字段定义](../../DATASET.md)*
