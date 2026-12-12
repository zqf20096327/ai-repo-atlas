# aws/deep-learning-containers

⭐ 1,213 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**在 AWS 上运行 AI/ML 工作负载的预构建 Docker 镜像集**

AWS Deep Learning Containers（DLCs）是为在 AWS 上运行 AI/ML 工作负载提供的预构建 Docker 镜像，每张镜像经过测试并修补安全漏洞。镜像覆盖 PyTorch、TensorFlow 训练与推理、vLLM、SGLang、Ray、Scikit-learn、XGBoost 等框架，发布到 EC2、SageMaker、EKS、Lambda 等环境，含 GPU/CPU/ARM64 变体。README 持续列出各框架镜像的版本发布、破坏性变更与支持政策，并提供文档与教程入口；Ubuntu 系镜像因许可原因不承诺安全补丁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 PyTorch/TensorFlow/vLLM/SGLang/Ray 等框架的预构建镜像
- 镜像经测试并修补安全漏洞，含 GPU/CPU/ARM64（Graviton）变体
- 发布渠道覆盖 EC2、SageMaker、EKS、SageMaker HyperPod、Lambda
- 持续发布版本公告、破坏性变更说明与支持政策

## 适用场景

- 在 SageMaker 上部署训练或推理端点而无需自行维护 CUDA 环境
- 在 EC2/EKS 上用 vLLM 或 SGLang 镜像运行 LLM 推理服务
- 用 Ray Train DLC 在多 GPU 节点做分布式训练

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  AWS Deep Learning Containers
> L22: AWS Deep Learning Containers (DLCs) are pre-built Docker images for running AI/ML workloads on AWS. Each image is t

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `8af9711129ed` · [字段定义](../../DATASET.md)*
