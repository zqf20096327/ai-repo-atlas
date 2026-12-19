# NVIDIA/aistore

⭐ 1,985 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/aistore) · [官网](https://docs.nvidia.com/aistore) · 组织维护

**面向 AI 应用的可扩展分布式对象存储系统**

AIStore 是 NVIDIA 开源的轻量级分布式存储栈，以弹性集群形式运行，可在运行时扩缩节点，支持从单台 Linux 机器到裸金属集群的部署，可选 Kubernetes。它原生操作集群内与远程（多云后端）数据，提供 S3 兼容 API、Go/Python SDK、集成 CLI，支持纠删码、n 路镜像等高可用机制。面向 AI 训练场景提供 Get-Batch 一次性取整批训练数据、ETL 卸载、TAR 等归档格式的一等支持，以及 PyTorch 数据集/采样器/数据加载器集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多云后端统一访问（AWS S3、GCS、Azure、OCI）与 S3 兼容 API
- Get-Batch 单次调用取整批训练数据并按序组装 TAR
- ETL 卸载：inline 或 offline 在数据近旁执行数据变换
- PyTorch 集成（数据集、采样器、dataloaders）与 Python SDK

## 适用场景

- 为大规模 ML 训练提供训练数据的批量读取与存储
- 统一管理分布在不同云厂商桶中的数据集
- 在数据近旁执行 ETL 变换以减少数据搬运
- 用 Kubernetes Operator/Helm 在生产环境部署存储集群

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L6: AIStore (AIS) is a lightweight distributed storage stack tailored for AI applications. It's an elastic cluster that 
> L27: * ✅ **Get-Batch:** Retrieve multiple objects and/or archived files with a single call. Designed for ML/AI pipelines

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aistore 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1968 --> 1986
    line [1969, 1971, 1972, 1974, 1975, 1976, 1977, 1981, 1982, 1983, 1984, 1985, 1985]
```

2026-11-20 1,969 → 2026-12-19 1,985（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2e873a6d94c5` · [字段定义](../../DATASET.md)*
