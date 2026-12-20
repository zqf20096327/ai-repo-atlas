# aws/deep-learning-containers

⭐ 1,214 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**面向 AWS 用户的预构建 AI/ML Docker 镜像集**

AWS 官方维护的深度学习容器镜像仓库：提供内置匹配 CUDA/NCCL/Python 环境的 Docker 镜像，覆盖 LLM 推理（vLLM/SGLang/llama.cpp）、多模态与语音、经典模型服务、分布式训练与 RL 后训练等场景，可在 EC2/EKS/SageMaker AI 上运行，支持 Graviton（ARM64）。镜像发布前在 EC2 上做功能与基准测试，约每周重建并按 SLA 修复 CVE。从 ECR Public 拉取无需 AWS 凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建镜像固定框架与 CUDA/NCCL/Python 栈，免去驱动与 wheel 匹配调试
- 内置 EFA 多节点训练推理、SageMaker AI 服务集成与 S3 权重流式读取
- 支持 EC2/EKS/SageMaker AI 与 Graviton（ARM64），浮动标签加固定版本标签
- 约每周重建镜像，CVE 修复按 14/28/180 天 SLA 分级处理

## 适用场景

- 在 EC2/EKS/SageMaker 上快速部署 LLM 推理服务
- 在 AWS 上做分布式模型训练与 RL 后训练
- 需要安全补丁与版本固定的生产级 ML 镜像
- 基于基础镜像自建定制深度学习环境

## 场景标签

`推理引擎` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Production-ready Docker images for AI/ML on AWS.
> L20: - **Ready to run.** Each image pins a framework with a matching CUDA, NCCL, and Python stack. You don't have to deb
> L21: - **Built for AWS.** EFA for multi-node training and inference, SageMaker AI serving integration, and model weights

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1209 --> 1215
    line [1210, 1211, 1212, 1211, 1210, 1212, 1213, 1214, 1214]
```

2026-11-21 1,210 → 2026-12-20 1,214（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82b16291afc2` · [字段定义](../../DATASET.md)*
