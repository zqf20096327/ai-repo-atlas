# last9/gpu-telemetry

⭐ 79 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/last9/gpu-telemetry) · [官网](https://last9.io/gpu-observability/) · 组织维护

**节点级 GPU 遥测 agent：把硬件指标归属到 K8s/Slurm 工作负载**

每节点运行一个 agent，将 NVML/DCGM/amdsmi/hl-smi 采集的 GPU 指标归一化为 OpenTelemetry 命名空间，以 OTLP 输出指标与日志，并通过 k8sprocessor/slurmprocessor 将数据点归属到 K8s pod/namespace 与 Slurm job/user。支持 NVIDIA/AMD/Intel Gaudi 硬件，提供 Helm 部署、systemd 运行、预构建 Collector 镜像、Grafana 仪表盘与 17 条告警规则。agent 本身不含厂商后端，可发送到任意 OTLP 后端；非 Prometheus 导出器、非后端、非 DCGM 替代品。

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

- 工作负载归属：GPU 指标关联 K8s pod 与 Slurm job 元数据
- 厂商中立 OTLP 输出，支持 NVIDIA/AMD/Intel Gaudi 三类硬件
- 提供 Helm 部署、systemd 单元与预构建 Collector 镜像
- 内置 Grafana 仪表盘与 17 条 Prometheus 告警规则

## 适用场景

- 排查集群中哪支任务在占用或空转 GPU
- 按团队/任务/模型维度做 GPU 用量核算
- 多节点 GPU 集群的健康与空闲检测监控

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L17: `l9gpu` closes the loop. One agent per node emits vendor-neutral OTLP with
> L91: **Kubernetes** — `k8sprocessor` enriches each GPU data
> L113: XID), DCGM profiling, inference engines (vLLM, SGLang, TGI, Triton, NIM),

## 星数曲线

```mermaid
xychart-beta
    title "last9/gpu-telemetry 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-12-04", "2026-12-06"]
    y-axis "stars" 75 --> 80
    line [76, 77, 78, 79, 79]
```

2026-11-06 76 → 2026-12-06 79（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a64e08e51985` · [字段定义](../../DATASET.md)*
