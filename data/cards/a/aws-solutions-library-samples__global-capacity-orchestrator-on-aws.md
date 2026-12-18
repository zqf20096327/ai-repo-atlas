# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 59 · Python · MIT-0 · 推送 2026-12-17 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**在多 Region EKS 集群统一调度 AI/ML 与 HPC 加速算力的 AWS 平台**

AWS Solutions Guidance 项目：通过一条 IAM 认证的 API、CLI 与 MCP server，在用户配置的多个 AWS Region 的 EKS Auto Mode 集群上运行 LLM 训练/推理、批处理 ML 与 HPC 负载。机制包括容量感知放置（读取 Spot 得分、价格历史、ODCR、Capacity Block）、按需启动 GPU/Trainium/Inferentia 节点池、跨 Region 推理端点自动故障转移，可选接入 AWS PCS（Slurm）与 SageMaker HyperPod。通过 git clone 与 CLI 容器脚本部署，需要 AWS 账户与容器运行时。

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

- 单命令在多 Region 部署 vLLM/SGLang/Triton 推理端点并自动故障转移
- 容量感知放置：读取 Spot 得分、价格历史、ODCR 与 Capacity Block for ML
- gco autopilot 打通 Claude Code / OpenAI Codex / OpenCode 与内置 MCP server
- 默认集成 KEDA、Volcano、Kueue、KubeRay、Kubeflow Trainer 等组件

## 适用场景

- 单 Region GPU 容量不够时把训练或批处理任务跨 Region 分发
- 一条命令在多个 Region 部署带故障转移的模型推理端点
- 用 IAM 凭证替代逐集群 kubeconfig 管理多区域集群
- 让 AI agent 通过 MCP server 代为操作集群与作业

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **Global Capacity Orchestrator (GCO)** runs accelerated workloads — LLM training and inference, batch ML, HPC — on 
> L91:  A SigV4 API, the `gco` CLI and an MCP server reach every Region with the AWS credentials you already have, with no
> L97: - **Agent-ready.** `gco autopilot` opens Claude Code, OpenAI Codex or OpenCode on Amazon Bedrock with the GCO MCP s

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 54 --> 60
    line [55, 56, 57, 58, 59, 59]
```

2026-11-19 55 → 2026-12-18 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8d52c64c386d` · [字段定义](../../DATASET.md)*
