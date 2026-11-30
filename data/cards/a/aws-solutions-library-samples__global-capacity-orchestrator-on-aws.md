# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 57 · Python · MIT-0 · 推送 2026-11-29 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**多区域 GPU/加速器算力编排平台：统一 API 提交训练与推理任务**

在 AWS EKS Auto Mode 集群上运行 LLM 训练、推理、批量 ML 与 HPC 工作负载的编排平台：通过 IAM 认证的 API、CLI 与 MCP 服务器访问多个 AWS Region，读取 Spot 价格历史与容量预留做容量感知调度，跨区域部署 vLLM/SGLang/Triton 推理端点并经 Global Accelerator 自动故障转移，提供仪表盘展示队列、成本与利用率。部署用 CDK，通过 git clone 与 dev container 一条命令安装；可选接入 AWS PCS (Slurm) 与 SageMaker HyperPod。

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

- 容量感知调度：读取 Spot 分数、价格历史、ODCR/Capacity Block 选区放置任务
- 一条命令在多 Region 部署 vLLM/SGLang/Triton 端点并自动故障转移
- SigV4 API + gco CLI + MCP 服务器统一入口，复用现有 AWS 凭证
- gco autopilot 将 Claude Code/Codex/OpenCode 接入 GCO MCP 服务器

## 适用场景

- 在单 Region 容量不够时跨多 Region 批量运行 GPU 训练任务
- 一条命令在多个区域部署带故障转移的 LLM 推理端点
- 在 AWS 上统一管理 Slurm/HyperPod/EKS 等多种计算后端

## 场景标签

`推理引擎` `MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L31: **Global Capacity Orchestrator (GCO)** runs accelerated workloads — LLM training and inference, batch ML, HPC — on 
> L71: - **One authenticated front door.** A SigV4 API, the `gco` CLI and an MCP server reach every Region with the AWS cr
> L73: - **Inference in every Region.** One command deploys vLLM, SGLang or Triton endpoints everywhere, with automatic fa

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 51 --> 58
    line [52, 53, 52, 53, 55, 56, 57, 57]
```

2026-10-27 52 → 2026-11-30 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2e06051dc515` · [字段定义](../../DATASET.md)*
