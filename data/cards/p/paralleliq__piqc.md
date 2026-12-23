# paralleliq/piqc

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/paralleliq/piqc) · [官网](https://www.paralleliq.ai) · 组织维护

**扫描 Kubernetes GPU 推理集群，找出闲置与错配造成的浪费**

piqc 是面向 Kubernetes 集群的只读推理事实采集器（Apache 2.0），自动发现 vLLM 与 Ray Serve 部署，采集模型、GPU、KV 缓存、吞吐等事实，检测闲置分配、层级错配、暗容量、碎片化等浪费类型，输出含 MFU 与每千 token 成本的成本报告，支持 table/YAML/JSON 格式。硬件采集采用插件机制，vLLM 采集器由本仓库维护。可通过 Kubernetes Job、PyPI（pipx）、Docker 或源码运行；持续监控与自动修复需其商业平台。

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

- 只读扫描，无需 agent、sidecar 或永久安装
- 检测五类浪费：闲置分配、层级错配、暗容量、碎片化、待调度 GPU pod
- 采集 vLLM 运行时指标（延迟分位数、token 吞吐、KV 缓存利用率）
- 硬件采集插件化（NVIDIA DCGM、AMD ROCm/rocm-smi）

## 适用场景

- 评估当前集群正在浪费多少 GPU 支出
- 排查低利用率或配在过大 GPU 层的推理部署
- 以 CronJob 定期扫描跟踪浪费随时间的变化
- 以每千 token 成本向业务方汇报推理成本

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: piqc is an open-source inference fact collector for Kubernetes clusters. It collects model-aware facts — what is ru
> L43: It works with any Kubernetes cluster running GPU inference workloads — GKE, EKS, AKS, on-prem, or bare metal. vLLM 

## 星数曲线

```mermaid
xychart-beta
    title "paralleliq/piqc 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 31, 31]
```

2026-11-24 32 → 2026-12-23 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `22cd5c6a03ef` · [字段定义](../../DATASET.md)*
