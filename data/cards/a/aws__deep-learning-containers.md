# aws/deep-learning-containers

⭐ 1,215 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**给 ML 开发者提供 AWS 上预构建可运行的深度学习容器镜像**

AWS 官方维护的 Docker 镜像集合，覆盖 LLM 推理（vLLM/SGLang/llama.cpp）、多模态与语音服务、经典 ML 模型服务、PyTorch/TensorFlow 训练与 RL 后训练等场景。镜像内置与框架匹配的 CUDA/NCCL/Python 栈，集成 EFA 多节点训练、SageMaker AI 部署与 S3 权重流式加载；发布前在 EC2 实例上运行功能与基准测试，约每周重建并按 SLA 修复 CVE。可从 ECR Public 拉取，支持 EC2、EKS、SageMaker 与 Graviton 平台。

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

- 镜像预装匹配的 CUDA/NCCL/Python 栈，免除驱动与依赖调试
- 内置 EFA 多节点训练、SageMaker AI 服务与 S3 权重流式加载
- 支持镜像约每周重建，Critical CVE 14 天内修复（SLA）
- 提供浮动标签与锁定版本标签两种引用方式

## 适用场景

- 在 EC2 或 EKS 上用 Docker 快速拉起 LLM 推理服务
- 通过 SageMaker 端点部署转录、TTS、嵌入等模型
- 在 GPU 实例上运行分布式训练与微调
- 生产环境需要带 CVE 补丁 SLA 的框架镜像

## 场景标签

 · 领域:云计算/ML 基础设施

## 证据(README 行号)

> L5:  Production-ready Docker images for AI/ML on AWS.
> L20: - **Ready to run.** Each image pins a framework with a matching CUDA, NCCL, and Python stack. You don't have to deb
> L53: |**Serve LLMs**|vLLM|EC2 · EKS · SageMaker AI · Graviton|

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1209 --> 1216
    line [1212, 1211, 1210, 1212, 1213, 1214, 1215, 1215]
```

2026-11-26 1,212 → 2026-12-25 1,215（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4994ec74aa1a` · [字段定义](../../DATASET.md)*
