# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 60 · Python · MIT-0 · 推送 2026-12-18 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**跨 AWS 区域调度 GPU/加速器容量运行 AI 与 HPC 负载的平台**

GCO 在多个 AWS 区域的 EKS Auto Mode 集群上运行 LLM 训练推理、批量 ML 与 HPC 负载，通过单一 IAM 认证的 API、CLI 和 MCP 服务器接入。它读取现货投放评分、价格历史与容量预留来选择区域并放置作业，支持跨区域推理端点故障转移；可选接入 AWS PCS (Slurm) 与 SageMaker HyperPod 后端。通过 git clone 与脚本部署 CLI 容器，再用 CDK 部署控制面与各区域栈，需要 AWS 账号与凭据。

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

- 容量感知的跨区域作业放置与自动区域提交
- 一条命令部署 vLLM/SGLang/Triton 推理端点并自动故障转移
- 通过 API、CLI 与 MCP 服务器以 IAM 凭据统一访问全部区域
- 内置 KEDA、Volcano、Kueue、KubeRay、Kubeflow Trainer 等生态组件

## 适用场景

- 单区域 GPU 容量不够时把训练/推理突发扩展到多个区域
- 一条命令在多个区域部署带故障转移的推理端点
- 用 IAM 认证统一管理多集群访问而不分发 kubeconfig
- 运行 Slurm 负载并让 AWS 托管控制器

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **Global Capacity Orchestrator (GCO)** runs accelerated workloads — LLM training and inference, batch ML, HPC — on 
> L93:  A SigV4 API, the `gco` CLI and an MCP server reach every Region with the AWS credentials you already have, with no
> L99: - **Agent-ready.** `gco autopilot` opens Claude Code, OpenAI Codex or OpenCode on Amazon Bedrock with the GCO MCP s

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 59, 60]
```

2026-11-20 55 → 2026-12-19 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `08dd017aa623` · [字段定义](../../DATASET.md)*
