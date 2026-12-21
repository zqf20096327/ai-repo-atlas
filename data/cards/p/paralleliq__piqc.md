# paralleliq/piqc

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/paralleliq/piqc) · [官网](https://www.paralleliq.ai) · 组织维护

**K8s GPU 推理集群的只读浪费扫描器：定位闲置与超配 GPU**

面向 Kubernetes GPU 推理集群的开源事实采集工具，以只读方式收集 vLLM 部署的模型、GPU、KV 缓存与吞吐事实，识别闲置分配、层级错配、黑暗容量、碎片化与待调度 GPU pod 等浪费类型，并输出含 MFU、$/1K tokens、日浪费金额的成本报表。无需常驻 agent 或 sidecar，可经 Kubernetes Job、pipx、Docker 或源码运行；硬件采集以插件方式扩展，Ray Serve 部署仅检测基础信息，深度运行时指标限于 vLLM。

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

- 识别五类 GPU 浪费：闲置分配、层级错配、黑暗容量、碎片化、待调度 pod
- 只读采集，无常驻 agent/sidecar，扫描后即输出成本报表
- 输出 table/YAML/JSON/标准化 facts bundle 多种格式
- 硬件采集插件化（NVIDIA DCGM、AMD ROCm 等）

## 适用场景

- 扫描集群看当前 GPU 支出有多少被浪费
- 排查长期低利用率的推理部署并估算日浪费金额
- 检查集群的可观测性覆盖（DCGM/Prometheus/vLLM 抓取）
- 以定时任务持续跟踪浪费趋势并推送平台

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L23: piqc is an open-source inference fact collector for Kubernetes clusters. It collects model-aware facts — what is ru
> L36: Facts flow to the Paralleliq optimization layer, which maps waste to the model level and routes remediations throug
> L43: It works with any Kubernetes cluster running GPU inference workloads — GKE, EKS, AKS, on-prem, or bare metal. vLLM 

## 星数曲线

```mermaid
xychart-beta
    title "paralleliq/piqc 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-21"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 31, 31]
```

2026-11-22 32 → 2026-12-21 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8b424849fcfc` · [字段定义](../../DATASET.md)*
