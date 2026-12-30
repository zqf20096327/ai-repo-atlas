# ccfos/huatuo

⭐ 1,161 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ccfos/huatuo) · [官网](https://huatuo.tech/) · 组织维护 · 中文 README

**基于 eBPF 的 Linux 内核可观测性工具，内置 MCP 服务器**

滴滴开源、CCF 孵化的云原生操作系统可观测性项目：集成 kprobes/tracepoints/ftrace/eBPF 等内核动态追踪技术，提供内存、CPU 调度、网络、块 I/O 等内核子系统的细粒度指标，性能开销低于 1%。核心机制包括事件驱动的运行时上下文捕获（Instant Observability）、自动快照保留的 AutoTracing 与覆盖 CPU/内存/I/O/锁的持续性能剖析。通过 MCP 协议向 LLM 客户端暴露内核遥测数据，支持异常排查与火焰图比对；与 Prometheus、Grafana、Pyroscope、Elasticsearch 集成，支持内核 4.18 及以上版本。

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

- 基于 eBPF 的内核级观测，性能开销低于 1%
- AutoTracing 自动快照定位 CPU idle 下降、I/O 骤增等异常
- 内置 MCP 服务器，将内核遥测暴露给 LLM 客户端
- 覆盖 CPU/内存/PCIe 互联/NIC/存储及 GPU、NPU 等异构硬件

## 适用场景

- 排查云原生环境下的系统故障与性能抖动
- 通过 MCP 让 LLM 助手分析内核指标与事件上下文
- 对操作系统与应用进行持续性能剖析
- 监控包含 GPU/NPU 的 AI 基础设施主机

## 场景标签

 · 领域:云原生/系统可观测性

## 证据(README 行号)

> L24: **HUATUO**, named after Hua Tuo, a legendary physician in ancient China, is a cloud-native OS observability project
> L37: ## MCP Support
> L39: HUATUO exposes kernel telemetry through Model Context Protocol (MCP).

## 星数曲线

```mermaid
xychart-beta
    title "ccfos/huatuo 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 1153 --> 1162
    line [1154, 1155, 1156, 1157, 1158, 1157, 1160, 1159, 1157, 1160, 1161, 1161]
```

2026-12-01 1,154 → 2026-12-30 1,161（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `214ffb120290` · [字段定义](../../DATASET.md)*
