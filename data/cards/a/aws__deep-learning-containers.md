# aws/deep-learning-containers

⭐ 1,213 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**AWS 官方预构建 Docker 镜像集：在 AWS 上运行 AI/ML 负载**

AWS Deep Learning Containers 是一组预构建 Docker 镜像，用于在 EC2、EKS、SageMaker、HyperPod、Lambda 等 AWS 平台上运行 AI/ML 负载。镜像内置 PyTorch、TensorFlow、vLLM、SGLang、Ray、XGBoost 等框架及其 CUDA 依赖，经安全漏洞修补后通过 ECR 分发，按日期发布更新并维护支持政策（如 Ubuntu 基镜像不再保证安全修补）。面向在 AWS 上训练与部署模型的用户，无需自行组装 CUDA 与框架版本。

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

- 预构建 Docker 镜像覆盖训练与推理负载，经安全修补并测试
- 镜像内置 PyTorch、TensorFlow、vLLM、SGLang、Ray、XGBoost 等框架及 CUDA/EFA 依赖
- 支持 EC2/EKS/SageMaker/HyperPod/Lambda 多种 AWS 平台目标
- 通过 ECR 分发，按区域提供账户 ID

## 适用场景

- 在 SageMaker 终端节点上部署 LLM 推理服务
- 在 EKS 上搭建分布式训练集群
- 在 EC2 GPU 实例上运行 vLLM/SGLang 模型服务
- 使用 Ray Train DLC 做多 GPU 微调

## 场景标签

 · 领域:云计算/ML 基础设施

## 证据(README 行号)

> L22: AWS Deep Learning Containers (DLCs) are pre-built Docker images for running AI/ML workloads on AWS. Each image is t
> L5:  One stop shop for running AI/ML on AWS

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-11"]
    y-axis "stars" 1200 --> 1214
    line [1201, 1202, 1201, 1202, 1203, 1210, 1211, 1212, 1211, 1210, 1212, 1213, 1213]
```

2026-11-12 1,201 → 2026-12-11 1,213（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `4373af402d87` · [字段定义](../../DATASET.md)*
