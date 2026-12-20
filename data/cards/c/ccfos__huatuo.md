# ccfos/huatuo

⭐ 1,157 · Go · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ccfos/huatuo) · [官网](https://huatuo.tech/) · 组织维护 · 中文 README

**面向云原生/Linux 内核的 eBPF 可观测性平台**

滴滴开源、CCF 孵化的云原生操作系统可观测性项目，基于 kprobes、tracepoints、ftrace、eBPF 等内核动态追踪技术，提供内存、CPU 调度、网络、块 I/O 等内核级指标与运行时上下文自动捕获，覆盖 AutoTracing 与持续性能剖析，并可观测 GPU/NPU 等加速器。已在滴滴生产环境大规模部署。支持内核 4.18 及以上，通过 Docker 运行，与 Prometheus、Grafana、Elasticsearch 等栈集成，提供 Go 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- eBPF 内核级观测，性能开销低于 1%
- 事件驱动的运行时上下文捕获与 AutoTracing 快照留存
- 覆盖 CPU/内存/I/O/锁的持续性能剖析
- 与 Prometheus/Grafana/Pyroscope/Elasticsearch 集成并关联 K8s 容器标签

## 适用场景

- 排查云原生环境下的 CPU idle 下降、I/O 突增等性能抖动
- 对操作系统和应用做持续性能剖析
- 观测含 GPU/NPU 的异构计算基础设施
- Kubernetes 集群的内核级监控与告警数据采集

## 场景标签

 · 领域:基础设施/可观测性

## 证据(README 行号)

> L24: **HUATUO**, named after Hua Tuo, a legendary physician in ancient China, is a cloud-native OS observability project
> L34: - **Heterogeneous Computing Hardware**: Encompassing core system components such as CPUs, memory, PCIe interconnect

## 星数曲线

```mermaid
xychart-beta
    title "ccfos/huatuo 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1150 --> 1161
    line [1151, 1152, 1153, 1154, 1155, 1156, 1157, 1158, 1157, 1160, 1159, 1157, 1157]
```

2026-11-21 1,151 → 2026-12-20 1,157（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `d1d6ffde99de` · [字段定义](../../DATASET.md)*
