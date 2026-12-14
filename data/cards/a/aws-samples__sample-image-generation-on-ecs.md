# aws-samples/sample-image-generation-on-ecs

⭐ 3 · Python · MIT-0 · 推送 2026-12-12 · [GitHub](https://github.com/aws-samples/sample-image-generation-on-ecs) · [官网](https://aws.amazon.com/blogs/containers/high-quality-cost-effective-ai-image-generation-on-amazon-ecs/) · 组织维护

**在 AWS ECS 上用 Inferentia2/GPU 部署文生图服务的示例工程**

AWS 官方示例仓库，部署 Z-Image-Turbo（6B 参数扩散 transformer）文生图平台：双推理后端（Inferentia2 按分辨率编译、GPU 任意分辨率）挂在内网 ALB 后，WebSocket 实时推送去噪中间帧。由 6 个 CDK 栈组成，配套 Step Functions + AWS Batch 离线编译管线（NEFF 缓存于 EFS，DynamoDB 跟踪版本）、CodePipeline CI/CD、Cognito 鉴权、React 前端与 Makefile 运维命令。首次部署约 45 分钟，依赖 AWS 账户及服务配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双推理后端：inf2.8xlarge 固定分辨率（512/768/1024）+ g5.2xlarge 任意分辨率（8 整除）
- Step Functions + Batch 离线编译模型，EFS 缓存使容器启动到服务约 2 分钟
- WebSocket 实时流式输出去噪中间帧
- 6 个 CDK 栈 + CodePipeline CI/CD + make destroy 一键销毁

## 适用场景

- 在 AWS 上搭建成本可控的文生图服务
- 参考 AWS 官方示例学习 Inferentia2/Neuron 模型编译与部署
- 需要按分辨率分流推理请求的图像生成平台

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Production image generation platform running Z-Image-Turbo (a 6B-parameter diffusion transformer) on Amazon ECS. Bui
> L13: 3. **Lambda** handles request — API (FastAPI/Mangum), WebSocket (streaming), Enhance (Bedrock). Saves to S3 + Dynam
> L15: 5. **ECS Inference** — 4 services: 512/768/1024 on inf2.8xlarge + GPU on g5.2xlarge. Least-outstanding-requests rou


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `d3b4b9a75f03` · [字段定义](../../DATASET.md)*
