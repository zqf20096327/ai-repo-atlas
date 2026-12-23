# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 60 · Python · MIT-0 · 推送 2026-12-22 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**在自选 AWS 区域运行 AI 与 HPC GPU 工作负载的开源编排平台**

部署在用户自己 AWS 账户中的 AI/HPC 工作负载编排平台：在 EKS Auto Mode 集群上运行 LLM 训练与推理、批处理 ML 和 HPC 任务，通过单一 IAM 认证的 API、CLI 与 MCP 服务器跨一个或多个区域提交作业。提供容量感知的区域选择（读取 spot 分数、价格历史、容量预留）、跨区域推理端点自动故障转移、EFS/FSx 输出持久化，并内置 KEDA、Volcano、Kueue、KubeRay 等生态组件与 Prometheus/Grafana 观测栈。面向需要在多区域调度 GPU 加速器的 ML 工程师与平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令部署，跨任意数量 AWS 区域的 EKS Auto Mode 集群
- 容量感知放置：--auto-region 按 spot 分数/价格/容量预留选区域
- 一键部署 vLLM/SGLang/Triton 推理端点并自动跨区域故障转移
- 提供 REST API、gco CLI 与 MCP 服务器，可自建调度器

## 适用场景

- 在多个 AWS 区域调度 LLM 训练与批处理 GPU 作业
- 跨区域部署推理端点并获得自动故障转移
- 作业必须留在指定区域（数据驻留/容量预留）时保持统一 API
- 在自有调度器或平台上复用 GCO 的 REST API

## 场景标签

`MLOps` `推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **Global Capacity Orchestrator (GCO)** is an open-source platform for AI and HPC workloads that you deploy in your 
> L34: LLM training and inference, batch ML and HPC run on EKS Auto Mode clusters in the AWS Regions you choose, one or ma
> L111:  The job, queue, template, inference and cost operations are an IAM-authenticated REST API with OpenAPI documents 

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-23"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 59, 60, 60]
```

2026-11-24 55 → 2026-12-23 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `332d8406500a` · [字段定义](../../DATASET.md)*
