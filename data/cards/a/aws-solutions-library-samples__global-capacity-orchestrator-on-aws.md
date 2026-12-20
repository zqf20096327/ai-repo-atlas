# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 60 · Python · MIT-0 · 推送 2026-12-18 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**在多 AWS 区域编排 GPU 等算力，运行 LLM 训练推理与 HPC 负载**

在 AWS 上部署的算力编排平台：通过单条命令拉起 EKS Auto Mode 集群，跨多区域发现 NVIDIA GPU、Trainium、Inferentia 与 CPU 的实际容量并放置负载，提供 IAM 认证的 API、CLI 与 MCP server 统一入口，推理端点经 Global Accelerator 自动跨区域故障转移。可选接入 AWS PCS (Slurm) 与 SageMaker HyperPod。面向需要运行大规模 GPU 训练、推理与 HPC 负载的平台/ML 工程师。以 CDK 应用形式部署，CLI 经容器脚本安装。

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

- 容量感知放置：读取 spot 分数、价格历史、ODCR 与 Capacity Blocks 后选区域
- 单命令跨区域部署 vLLM、SGLang 或 Triton 推理端点并自动故障转移
- SigV4 API、gco CLI 与 MCP server 共用现有 AWS 凭证，无需分发 kubeconfig
- gco autopilot 可接入 Claude Code 等编码代理并预连 GCO MCP server

## 适用场景

- 单区域 GPU 容量不够时把训练/批量任务分散到多个 AWS 区域
- 一条命令在多区域部署 LLM 推理端点并获得冗余
- 用 IAM 凭证统一管理多集群访问而不维护 kubeconfig
- 运行 Slurm 负载但让 AWS 托管控制器

## 场景标签

`推理引擎` `模型训练` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L33: **Global Capacity Orchestrator (GCO)** runs accelerated workloads — LLM training and inference, batch ML, HPC — on 
> L92: - **One authenticated front door.**
> L96:  One command deploys vLLM, SGLang or Triton endpoints everywhere, with automatic failover through Global Accelerato

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 59, 60, 60]
```

2026-11-21 55 → 2026-12-20 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `9cd816583936` · [字段定义](../../DATASET.md)*
