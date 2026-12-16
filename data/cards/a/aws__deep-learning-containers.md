# aws/deep-learning-containers

⭐ 1,213 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**为 AWS 用户提供预构建的 AI/ML 运行 Docker 镜像集**

AWS 官方发布的深度学习容器镜像集合：每个镜像内置匹配的框架、CUDA、NCCL 与 Python 栈，免去驱动与依赖调试；内置 EFA 多节点训练/推理、SageMaker AI 服务集成与 S3 权重流式读取。镜像发布前在 EC2 上运行功能、模型与基准测试，支持版本约每周重建并按 SLA 修复 CVE。用途覆盖 LLM 推理（vLLM/SGLang/llama.cpp 等）、多模态与语音、经典 ML 服务、训练与 RL 后训练。面向在 AWS（EC2/EKS/ECS/SageMaker）上部署 AI/ML 的用户。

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

- 镜像预置框架与匹配的 CUDA/NCCL/Python 栈
- ECR Public 无 AWS 凭据即可拉取，docker run 直接部署 LLM 服务
- 覆盖推理、多模态、经典 ML 服务、训练与 RL 后训练场景
- CVE 修复 SLA：Critical 14 天、High 28 天

## 适用场景

- 在 EC2 GPU 机器上一条 docker run 命令启动 vLLM 服务
- 将模型部署到 SageMaker AI 端点
- 在 EKS 上进行多节点分布式训练与推理
- 基于基础镜像自行构建定制深度学习环境

## 场景标签

 · 领域:云计算/AI 基础设施

## 证据(README 行号)

> L5:  Production-ready Docker images for AI/ML on AWS.
> L20: - **Ready to run.** Each image pins a framework with a matching CUDA, NCCL, and Python stack. You don't have to deb
> L21: - **Built for AWS.** EFA for multi-node training and inference, SageMaker AI serving integration, and model weights

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-16"]
    y-axis "stars" 1201 --> 1214
    line [1202, 1203, 1210, 1211, 1212, 1211, 1210, 1212, 1213, 1213]
```

2026-11-17 1,202 → 2026-12-16 1,213（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8151b2843541` · [字段定义](../../DATASET.md)*
