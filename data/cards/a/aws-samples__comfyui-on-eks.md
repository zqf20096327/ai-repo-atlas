# aws-samples/comfyui-on-eks

⭐ 168 · Shell · MIT-0 · 推送 2026-12-29 · [GitHub](https://github.com/aws-samples/comfyui-on-eks) · 组织维护

**在 Amazon EKS 上用 CDK 部署带 GPU 自动扩缩的 ComfyUI**

AWS 官方示例仓库，提供一套基于 AWS CDK 与 EKS Blueprints 的基础设施代码，用于在 Amazon EKS 集群上部署 ComfyUI：Karpenter 按需供给 GPU 节点并在空闲时缩容到零，Spot 实例降低 GPU 成本，模型从 S3 同步到节点本地 Instance store NVMe 加速加载，生成图像经 S3 CSI 驱动直接写入 S3，外部访问经 CloudFront VPC Origins 到内部 ALB。内置自定义 ComfyUI 节点接入 Amazon Bedrock，提供提示词增强、图像理解和 Luma Ray v2 文生视频。通过脚本自动化部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CDK IaC 一键部署 EKS + Karpenter GPU 节点，空闲缩容到零
- 模型从 S3 同步到 Instance store NVMe，Lambda 事件触发多节点同步
- 内置 Bedrock 自定义节点：Claude 等模型的提示词增强与 Luma Ray v2 文生视频
- 生成图像经 Mountpoint S3 CSI 直接写入 S3，CloudFront 私有访问

## 适用场景

- 在 AWS 上搭建可弹性伸缩的 ComfyUI 图像生成服务
- 团队通过 API 调用 ComfyUI 工作流集成到自有平台
- 使用 Bedrock 模型做提示词增强和短视频生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A solution to deploy ComfyUI on Amazon EKS with GPU acceleration, auto-scaling, and secure external access via Cloud
> L7: 1. **Infrastructure as Code (IaC) Deployment**: Using AWS CDK and Amazon EKS Blueprints to manage the Amazon EKS clu
> L79: This solution includes custom ComfyUI nodes that connect to Amazon Bedrock foundation models, enabling cloud-powere

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/comfyui-on-eks 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-12-31 167 → 2027-01-02 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c022e55e81af` · [字段定义](../../DATASET.md)*
