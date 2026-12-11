# NVIDIA/aistore

⭐ 1,983 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/aistore) · [官网](https://docs.nvidia.com/aistore) · 组织维护

**为 AI 应用提供的可弹性伸缩的分布式对象存储**

AIStore 是面向 AI 应用负载的轻量级分布式存储栈，以弹性集群形式运行，可在运行时增减节点，部署范围覆盖单台 Linux 机器到任意规模的裸金属集群，支持有或没有 Kubernetes 的部署方式。它原生操作集群内与远端（多云）数据，提供 S3 兼容 API 与 Go/Python SDK、集成 CLI、Prometheus/Grafana 监控、n-way 镜像与纠删码的高可用机制，并包含 30 多种批处理作业（复制、预取、ETL、Get-Batch 等）。针对 ML 训练场景提供 PyTorch 数据集/采样器/dataloader 集成。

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

- 多云后端访问（AWS S3、GCS、Azure、OCI）与统一命名空间
- S3 兼容 API 加原生 HTTP API（Go/Python SDK 与 CLI）
- ETL Offload 与 Get-Batch：在数据近端执行转换、单次调用取回整个训练批次
- 支持 TAR/TGZ/TAR.LZ4/ZIP 归档的分片序列化与 PyTorch 数据加载集成

## 适用场景

- 为 ML 训练流水线提供高吞吐的数据读取与批次获取
- 在本地或 K8s 集群上部署分布式对象存储并挂接多云桶
- 对数据集执行近数据端的批量转换（ETL）
- 用 PyTorch dataloader 直接读取 AIS 中的训练数据

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L6: AIStore (AIS) is a lightweight distributed storage stack tailored for AI applications. It's an elastic cluster that 
> L27: * ✅ **Get-Batch:** Retrieve multiple objects and/or archived files with a single call. Designed for ML/AI pipelines
> L79: * PyTorch integration and usage examples

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/aistore 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 1968 --> 1984
    line [1970, 1969, 1971, 1972, 1974, 1975, 1976, 1977, 1981, 1982, 1983, 1983]
```

2026-11-12 1,970 → 2026-12-11 1,983（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f640c20e3b13` · [字段定义](../../DATASET.md)*
