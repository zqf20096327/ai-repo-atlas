# aws-solutions-library-samples/global-capacity-orchestrator-on-aws

⭐ 60 · Python · MIT-0 · 推送 2026-12-23 · [GitHub](https://github.com/aws-solutions-library-samples/global-capacity-orchestrator-on-aws) · [官网](https://aws-solutions-library-samples.github.io/global-capacity-orchestrator-on-aws/) · 组织维护

**在自选 AWS 区域运行 AI/HPC GPU 工作负载的开源编排平台**

部署在用户自己 AWS 账户中的开源平台：通过 EKS Auto Mode 集群运行 LLM 训练与推理、批处理 ML 和 HPC 负载，统一经 IAM 认证的 API、CLI 与 MCP server 访问。提供跨区域容量查询（gco capacity）、按容量信号自动选区（--auto-region）、推理端点跨区域部署与自动故障转移；可选接入 AWS PCS（Slurm）与 SageMaker HyperPod 作为额外计算后端。通过 cdk.json 配置调度器、存储与可选服务，仪表盘展示全局集群状态与成本。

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

- 单一 IAM 认证 API/CLI/MCP 入口覆盖一个或多个 AWS 区域
- gco capacity 读取 spot 放置分数、价格历史与容量预留，--auto-region 按容量排序选区
- 一条命令部署 vLLM、SGLang 或 Triton 推理端点，商业分区经 Global Accelerator 自动跨区域故障转移
- gco autopilot 打开 Claude Code、OpenAI Codex 或 OpenCode 并预接 GCO MCP server

## 适用场景

- 跨多个 AWS 区域运行 GPU 训练与批处理作业并自动选择有容量的区域
- 在指定区域部署推理端点并需要自动跨区域冗余
- 为蛋白质设计等大规模 AI 实验在多区域调度数百至上千 GPU
- 用 Slurm/HyperPod 负载挂到统一 API 之下而无需自行管理多套集群

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L33: **Global Capacity Orchestrator (GCO)** is an open-source platform for AI and HPC workloads that you deploy in your 
> L34: LLM training and inference, batch ML and HPC run on EKS Auto Mode clusters in the AWS Regions you choose, one or ma
> L109: - **Agent-ready.** `gco autopilot` opens Claude Code, OpenAI Codex or OpenCode on Amazon Bedrock with the GCO MCP 

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions-library-samples/global-capacity-orchestrator-on-aws 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-24"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 59, 60, 60]
```

2026-11-25 55 → 2026-12-24 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4ce87d70b7da` · [字段定义](../../DATASET.md)*
