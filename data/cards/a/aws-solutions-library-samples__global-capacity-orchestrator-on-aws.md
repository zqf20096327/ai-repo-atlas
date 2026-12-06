# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 57 · Python · MIT-0 · 推送 2026-12-05 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**在 AWS 多区域 EKS 集群上编排 GPU 训练与推理的平台**

部署在 AWS 上的多区域算力编排平台：通过一条命令创建 EKS Auto Mode 集群，读取 Spot 价格、容量预留与训练计划做容量感知调度，以统一的 IAM 认证 API、gco CLI 与 MCP 服务器面向用户，支持 NVIDIA GPU、Trainium、Inferentia 等加速器的按需节点，并可一键在各区域部署 vLLM/SGLang/Triton 推理端点、通过 Global Accelerator 做跨区域故障转移。可选接入 AWS PCS（Slurm）与 SageMaker HyperPod。以 CDK 应用形式从源码部署，运行依赖 AWS 账户与容器运行时。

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

- 统一 IAM 认证 API/CLI/MCP 跨区域提交任务与部署推理端点
- 容量感知调度：读取 Spot 价格、ODCR、Capacity Block、训练计划
- 一条命令在多区域部署 vLLM/SGLang/Triton 端点并自动故障转移
- gco autopilot 接入 Claude Code/Codex/OpenCode 等 agent 引擎

## 适用场景

- GPU 训练任务超出单个区域容量时跨区域调度
- 一条命令在多个区域部署大模型推理端点
- 用 Slurm 或 HyperPod 后端统一管理多区域算力
- 让 AI agent 通过 MCP 服务器代为部署与查询容量

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L31: **Global Capacity Orchestrator (GCO)** runs accelerated workloads — LLM training and inference, batch ML, HPC — on 
> L90:  One command deploys vLLM, SGLang or Triton endpoints everywhere, with automatic failover through Global Accelerato
> L93: - **Agent-ready.** `gco autopilot` opens Claude Code, OpenAI Codex or OpenCode on Amazon Bedrock with the GCO MCP s

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 51 --> 58
    line [52, 53, 55, 56, 57, 57]
```

2026-11-06 52 → 2026-12-06 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `dfd18b9d6ba6` · [字段定义](../../DATASET.md)*
