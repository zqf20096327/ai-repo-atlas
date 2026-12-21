# NVIDIA/aistore

⭐ 1,985 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NVIDIA/aistore) · [官网](https://docs.nvidia.com/aistore) · 组织维护

**面向 AI 应用的分布式对象存储集群**

AIStore 是 NVIDIA 开源的轻量级分布式存储栈，面向 AI/ML 工作负载组织训练数据。以弹性集群形式部署，可在运行时扩缩节点，支持带或不带 Kubernetes、从单台 Linux 机器到裸金属集群的多种部署方式。提供 S3 兼容 API 及 Go/Python SDK、CLI、Prometheus/Grafana 监控、纠删码与多副本高可用机制；支持多云后端接入（S3/GCS/Azure/OCI）、按桶配置的 LRU 缓存、30 余种批处理作业（复制、预取、归档、ETL），并以 Get-Batch 单次调用取整批训练数据；提供 PyTorch 数据集/采样器/dataloader 集成。许可证为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多云后端接入（AWS S3/GCS/Azure/OCI）与 S3 兼容 API
- Get-Batch 单次调用取整批训练数据并组装 TAR
- 30 余种异步批处理作业（复制、预取、ETL、EC、镜像等）
- PyTorch 集成：数据集、采样器与 dataloader

## 适用场景

- 为大规模 ML 训练集中管理多云上的训练数据集
- 在数据近端执行 I/O 密集的 ETL 转换
- 用 LRU 缓存加速对远程云桶的重复读取
- 通过 PyTorch dataloader 直接从 AIS 读取训练批次

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L6: AIStore (AIS) is a lightweight distributed storage stack tailored for AI applications. It's an elastic cluster that 
> L14: * ✅ **Multi-Cloud Access:** Seamlessly access and manage content across multiple cloud backends (including AWS S3, 
> L27: * ✅ **Get-Batch:** Retrieve multiple objects and/or archived files with a single call. Designed for ML/AI pipelines

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aistore 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 1968 --> 1986
    line [1969, 1971, 1972, 1974, 1975, 1976, 1977, 1981, 1982, 1983, 1984, 1985, 1985]
```

2026-11-22 1,969 → 2026-12-21 1,985（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2d519dcbb029` · [字段定义](../../DATASET.md)*
