# paralleliq/piqc

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/paralleliq/piqc) · [官网](https://www.paralleliq.ai) · 组织维护

**扫描 Kubernetes 推理集群的 GPU 浪费的只读工具**

piqc 是一个面向 Kubernetes 集群的推理事实收集器：自动发现 vLLM 与 Ray Serve 部署，采集模型、GPU、KV 缓存与吞吐等事实，识别闲置分配、档位错配、暗容量、碎片化等浪费类型，并输出含 MFU 与每千 token 成本的成本报告。以 Kubernetes Job、pipx/Docker 本地运行或源码安装使用，只读、无常驻组件。持续监控与自动修复需配合 Paralleliq 平台。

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

- 自动发现跨命名空间的 vLLM 与 Ray Serve 推理部署
- 识别闲置分配、档位错配、暗容量、碎片化与待调度 GPU pod
- 支持 table/YAML/JSON/PIQC facts 多种输出格式
- 硬件采集可插拔，含 AMD Instinct 社区插件

## 适用场景

- 估算 Kubernetes 集群当前浪费的 GPU 开支
- 定期扫描以跟踪暗容量与档位错配的变化趋势
- 审计集群中 GPU 指标与可观测性栈的覆盖情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L23: piqc is an open-source inference fact collector for Kubernetes clusters. It collects model-aware facts — what is ru
> L43: It works with any Kubernetes cluster running GPU inference workloads — GKE, EKS, AKS, on-prem, or bare metal. vLLM 

## 星数曲线

```mermaid
xychart-beta
    title "paralleliq/piqc 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 31, 31]
```

2026-11-11 32 → 2026-12-10 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `909f81f2ec05` · [字段定义](../../DATASET.md)*
