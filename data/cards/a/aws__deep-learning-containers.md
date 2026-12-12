# aws/deep-learning-containers

⭐ 1,213 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**给在 AWS 上运行 AI/ML 工作负载的用户提供预构建 Docker 镜像**

AWS Deep Learning Containers（DLCs）是预构建的 Docker 镜像集合，用于在 AWS（EC2/EKS/SageMaker 等）上运行 AI/ML 工作负载。镜像按框架版本（PyTorch、TensorFlow、vLLM、SGLang、Ray 等）自动发布，每个镜像经过测试并修补安全漏洞。提供训练、推理与 LLM 服务镜像，覆盖 GPU/CPU/ARM64（Graviton）等变体；发布说明列出具体的镜像标签、框架版本与破坏性变更。用户按需拉取镜像部署，README 未包含本地安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建、经测试与安全修补的 AI/ML Docker 镜像，面向 EC2/EKS/SageMaker
- 覆盖 PyTorch、TensorFlow、vLLM、SGLang、Ray 等框架的自动发布版本
- 支持 GPU（含 Blackwell sm_120）、CPU 与 ARM64/Graviton 变体镜像
- 发布说明标注镜像标签、依赖版本升级与破坏性变更

## 适用场景

- 在 SageMaker 上部署 LLM 推理端点
- 在 EKS 上搭建分布式训练集群
- 在 EC2 GPU 实例上运行 vLLM/SGLang 服务
- 迁移 TorchServe 推理工作负载到 Ray Serve 镜像

## 场景标签

 · 领域:云计算/ML 基础设施

## 证据(README 行号)

> L22: AWS Deep Learning Containers (DLCs) are pre-built Docker images for running AI/ML workloads on AWS. Each image is t
> L5:  One stop shop for running AI/ML on AWS

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12"]
    y-axis "stars" 1200 --> 1214
    line [1202, 1201, 1202, 1203, 1210, 1211, 1212, 1211, 1210, 1212, 1213, 1213]
```

2026-11-13 1,202 → 2026-12-12 1,213（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2ede20409767` · [字段定义](../../DATASET.md)*
