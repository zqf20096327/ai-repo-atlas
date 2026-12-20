# last9/gpu-telemetry

⭐ 79 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/last9/gpu-telemetry) · [官网](https://last9.io/gpu-observability/) · 组织维护

**面向 GPU 集群的可观测性 agent：将硬件指标归属到具体负载**

l9gpu 是每个节点部署一个的 OTLP 遥测 agent，把 NVIDIA（NVML/DCGM）、AMD（amdsmi）、Intel Gaudi（hl-smi）的硬件指标标准化为 OpenTelemetry 命名空间输出，并通过 k8sprocessor/slurmprocessor 将指标归属到 K8s pod 或 Slurm 作业，支持按团队/作业核算空闲与成本。以 Python 包（pip）、Helm chart、systemd 与预构建 OTel Collector（Docker 镜像）分发，附带 Grafana 仪表盘与 Prometheus 告警规则。agent 本身不含厂商后端；不是 Prometheus exporter，也非 DCGM 替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 agent 输出厂商中立 OTLP（指标+日志），归属 K8s pod/部署与 Slurm 作业元数据
- 支持 NVIDIA（A100/H100/H200/B200/T4/A10/L4）、AMD MI300X/MI325X、Intel Gaudi 2/3
- 内置 vLLM/SGLang/TGI/Triton/NIM 推理引擎监控与 cost_monitor/fleet_health 组件
- 提供 4 个可导入的 Grafana 仪表盘与 17 条预置 Prometheus 告警规则

## 适用场景

- K8s 或 Slurm 集群中定位是哪个作业/团队在占用某块 GPU
- 按 pod、作业或模型核算 GPU 空闲与成本（FinOps）
- 接入任意 OTLP 后端统一采集 NVIDIA/AMD/Gaudi 混合集群指标
- 监控 vLLM、SGLang、TGI、Triton 等推理服务的 GPU 表现

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L18: `l9gpu` closes the loop. One agent per node emits vendor-neutral OTLP with
> L23: It works on NVIDIA, AMD, and Intel Gaudi today, and emits standard OpenTelemetry
> L53: |**Inference engines**|vLLM, SGLang, TGI, Triton, NIM|None|None|

## 星数曲线

```mermaid
xychart-beta
    title "last9/gpu-telemetry 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-20"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-21 78 → 2026-12-20 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `194d33983216` · [字段定义](../../DATASET.md)*
