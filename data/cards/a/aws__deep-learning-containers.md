# aws/deep-learning-containers

⭐ 1,213 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**为在 AWS 上运行 AI/ML 工作负载提供预构建 Docker 镜像**

AWS Deep Learning Containers（DLCs）是针对 AWS 平台预构建的 Docker 镜像集合，覆盖 PyTorch、TensorFlow 训练/推理/部署、vLLM、SGLang、Ray 等运行时，面向 EC2、EKS、SageMaker、HyperPod 等环境。每张镜像经过测试与安全漏洞修补，按日期发布更新日志并给出镜像标签。README 提供文档与可用镜像索引链接，未给出本地安装命令。注意：基于 Ubuntu 的 vLLM/SGLang 镜像因 Ubuntu Pro 许可缺失无法保证安全补丁，官方建议迁移到 Amazon Linux 版镜像。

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

- 提供预构建、经安全修补的 AI/ML Docker 镜像
- 覆盖 PyTorch、TensorFlow、vLLM、SGLang、Ray 等运行时镜像
- 面向 EC2、SageMaker、EKS、HyperPod、Lambda 多种 AWS 环境
- 自动发布机制持续更新镜像版本

## 适用场景

- 在 SageMaker 上部署训练与推理端点
- 在 EKS 上运行分布式训练或 LLM 服务
- 在 EC2 GPU 实例上直接启动预配置的深度学习环境

## 场景标签

 · 领域:AI 基础设施/云运行时

## 证据(README 行号)

> L5:  One stop shop for running AI/ML on AWS
> L22: AWS Deep Learning Containers (DLCs) are pre-built Docker images for running AI/ML workloads on AWS. Each image is t

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 13 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 1200 --> 1214
    line [1201, 1202, 1201, 1202, 1203, 1210, 1211, 1212, 1211, 1210, 1212, 1213, 1213]
```

2026-11-10 1,201 → 2026-12-09 1,213（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7eda1983b362` · [字段定义](../../DATASET.md)*
