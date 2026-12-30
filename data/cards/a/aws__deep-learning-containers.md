# aws/deep-learning-containers

⭐ 1,216 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/aws/deep-learning-containers) · [官网](https://aws.github.io/deep-learning-containers/) · 组织维护

**AWS 官方的 AI/ML 预构建 Docker 镜像集**

AWS Deep Learning Containers 提供一组在 AWS 上运行 AI/ML 的 Docker 镜像：每个镜像将框架与匹配的 CUDA、NCCL、Python 栈固定打包，覆盖 LLM 推理（vLLM、SGLang、llama.cpp 等）、多模态与语音、经典 ML 服务、训练与 RL 后训练等用途，可在 EC2、EKS、SageMaker AI 上部署。镜像由 AWS 构建与测试，按周左右重建并按 SLA 修复 CVE。使用方式为从 ECR Public 拉取镜像或通过 SageMaker SDK 部署；Ubuntu 版镜像因许可原因不保证安全补丁。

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

- 预构建镜像固定框架与 CUDA/NCCL/Python 版本匹配
- 支持 EC2、EKS、SageMaker AI、Graviton 多种部署目标
- 内置 EFA 多节点训练/推理与 S3 权重流式读取
- 镜像约每周重建，CVE 修复有 SLA（Critical 14 天）

## 适用场景

- 在 AWS GPU 机器上快速拉起 vLLM 等 LLM 服务
- 在 SageMaker AI 端点部署转录、嵌入、TTS 等模型服务
- 在 EKS 上用 DLC 做分布式训练与多节点推理
- 基于基础镜像自行构建定制深度学习环境

## 场景标签

 · 领域:云平台/AI 基础设施

## 证据(README 行号)

> L5:  Production-ready Docker images for AI/ML on AWS.
> L20: - **Ready to run.** Each image pins a framework with a matching CUDA, NCCL, and Python stack. You don't have to deb
> L53: |**Serve LLMs**|vLLM|EC2 · EKS · SageMaker AI · Graviton|

## 星数曲线

```mermaid
xychart-beta
    title "aws/deep-learning-containers 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1209 --> 1217
    line [1210, 1212, 1213, 1214, 1215, 1216, 1216]
```

2026-12-01 1,210 → 2026-12-30 1,216（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2d46591f6ee6` · [字段定义](../../DATASET.md)*
