# volcano-sh/volcano

⭐ 6,187 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/volcano-sh/volcano) · [官网](https://volcano.sh) · 组织维护 · 中文 README

**给 Kubernetes 集群调度 AI/大数据/HPC 批处理作业**

Volcano 是 CNCF 孵化的 Kubernetes 原生批调度系统，在标准 kube-scheduler 基础上扩展调度能力（基于 kube-batch 构建），用于管理 AI/ML/DL 训练、生物信息/基因组学及大数据等批处理与弹性负载。与 Spark、Flink、Ray、TensorFlow、PyTorch、Kubeflow、MPI、KubeGene 等框架提供集成，附带 admission、controller 组件及可选监控与仪表盘。通过 YAML、helm 或本地脚本安装在既有 Kubernetes 集群上，本地一键安装暂仅支持 x86_64。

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

- 扩展 kube-scheduler 的 Kubernetes 原生批调度
- 集成 Spark/Flink/Ray/PyTorch/Kubeflow/MPI 等框架
- 提供 YAML、helm、本地脚本三种安装方式与可选监控组件
- 提供拓扑感知调度（HyperNode）等调度能力（据 Talks 议题）

## 适用场景

- 在 Kubernetes 上运行分布式深度学习训练作业
- 金融/制造等场景的大数据离线批处理平台
- 基因组学与 HPC 作业的容器化调度
- 在线服务与离线作业混部提升资源利用率

## 场景标签

 · 领域:云原生基础设施/作业调度

## 证据(README 行号)

> L16: Volcano is a Kubernetes-native batch scheduling system, extending and enhancing the capabilities of the standard ku
> L18: These workloads commonly leverage AI, Big Data, and HPC frameworks such as Spark, Flink, Ray, TensorFlow, PyTorch, 
> L103: - Kubernetes 1.12+ with CRD support

## 星数曲线

```mermaid
xychart-beta
    title "volcano-sh/volcano 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6113 --> 6193
    line [6119, 6120, 6122, 6128, 6131, 6133, 6134, 6139, 6141, 6145, 6149, 6150, 6155, 6156, 6157, 6163, 6166, 6170, 6174, 6178, 6180, 6183, 6184, 6183, 6187, 6187]
```

2026-11-29 6,119 → 2026-12-28 6,187（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `fbfd74535208` · [字段定义](../../DATASET.md)*
