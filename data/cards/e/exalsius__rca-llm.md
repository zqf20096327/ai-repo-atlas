# exalsius/rca-llm

⭐ 10 · Python · Apache-2.0 · 推送 2026-04-24 · [GitHub](https://github.com/exalsius/rca-llm) · [官网](https://arxiv.org/abs/2603.02057) · 组织维护

**面向 LLM 推理系统的根因分析评测框架与数据集**

科研仓库，包含完整的实验框架与评测套件：通过 Ansible 在 Kubernetes 集群上自动化部署 k3s、GPU operator、Ray 与可观测性栈，注入 CPU/内存/GPU/网络故障，采集多模态遥测数据；llm-benchmark 提供多后端压测，rca-benchmark（RCAEval 改版）在自建遥测数据集上运行 20+ 种 RCA 算法（图因果、trace、多源等类别）。数据目录提供完整实验产物。面向研究 LLM 系统可靠性的科研人员，需 Kubernetes 集群复现实验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评测 20+ 种 RCA 算法（PC、BARO、MicroRank、RCD 等）的自定义 LLM 遥测数据集
- Ansible 自动化实验编排：k3s、GPU operator、Ray 集群与可观测性栈部署
- 支持 Falcon、Llama、Mistral、Gemma、Phi、Qwen 等 7B-11B 模型的故障注入实验
- 压测套件支持 VLLM、TGI、Triton、OpenAI API 等多后端

## 适用场景

- 复现论文中 LLM 推理系统故障场景下的 RCA 算法对比实验
- 为分布式 LLM 部署采集压力条件下的指标/日志/trace 遥测数据
- 在受控故障注入下评估自有 RCA 方法的表现

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L8: This repository contains the complete experimental framework and evaluation suite for our research on **Root Cause A
> L14: 1. **Comprehensive RCA Evaluation Framework**: We present the first systematic evaluation of root cause analysis me
> L45: ### 🔬 **`rca-benchmark/`** - Root Cause Analysis Evaluation Suite

## 星数曲线

```mermaid
xychart-beta
    title "exalsius/rca-llm 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c5ec80c8b359` · [字段定义](../../DATASET.md)*
