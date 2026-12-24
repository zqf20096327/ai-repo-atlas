# aws/deep-learning-containers

⭐ 1,215 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**给在 AWS 上运行 AI/ML 的开发者的生产级 Docker 镜像集**

AWS 官方维护的深度学习容器镜像集合，为 LLM 推理（vLLM/SGLang/llama.cpp）、多模态与语音服务、经典 ML 服务、分布式训练及 RL 后训练提供预构建镜像。每个镜像将框架与匹配的 CUDA、NCCL、Python 版本固定打包，发布前在 EC2 实例上运行功能、模型与基准测试；受支持的镜像约每周重建，CVE 修复有 SLA 承诺。镜像从 ECR Public 拉取，无需 AWS 凭据，支持 EC2/EKS/ECS/SageMaker 部署；注意 Ubuntu 基础镜像因缺少 Ubuntu Pro 授权不提供安全补丁保证。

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

- 预打包框架+CUDA/NCCL/Python 栈，免去驱动与 wheel 版本匹配
- 内置 EFA 多节点训练与推理支持、SageMaker 集成与 S3 模型权重流式读取
- 受支持镜像约每周重建，Critical CVE 14 天内修复（SLA）
- 浮动标签加固定版本标签（server-cuda-vX.Y.Z 永不变动）

## 适用场景

- 在 EC2/EKS/SageMaker 上部署 LLM 推理服务
- 无需自行调试 CUDA 版本即可启动分布式训练
- 以容器方式服务语音转录、嵌入与经典 ML 模型

## 场景标签

 · 领域:云基础设施/ML 部署

## 证据(README 行号)

> L5:  Production-ready Docker images for AI/ML on AWS.
> L20: - **Ready to run.** Each image pins a framework with a matching CUDA, NCCL, and Python stack. You don't have to deb
> L53: |**Serve LLMs**|vLLM|EC2 · EKS · SageMaker AI · Graviton|

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24"]
    y-axis "stars" 1209 --> 1216
    line [1212, 1211, 1210, 1212, 1213, 1214, 1215]
```

2026-11-25 1,212 → 2026-12-24 1,215（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c637aad15b6f` · [字段定义](../../DATASET.md)*
