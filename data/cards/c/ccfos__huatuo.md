# ccfos/huatuo

⭐ 1,162 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ccfos/huatuo) · [官网](https://huatuo.tech/) · 组织维护 · 中文 README

**滴滴开源的 eBPF Linux 内核可观测性工具，内置 MCP server**

由滴滴开源、CCF 孵化的云原生操作系统可观测性项目，通过 kprobes、tracepoints、ftrace、eBPF 等内核动态追踪技术，为云原生、AI 计算与裸金属基础设施提供内核级监控：覆盖内存管理、CPU 调度、网络与块 I/O，性能开销低于 1%。提供事件驱动的运行时上下文捕获、AutoTracing 自动快照留存与持续 Profiling。通过内置 MCP server 以 Model Context Protocol 暴露内核遥测数据供 agent 查询分析。Docker 一键运行，需内核 4.18+。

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
- AutoTracing 自动快照与事件驱动上下文捕获
- 内置 MCP server 暴露内核遥测供 agent 分析
- 集成 Prometheus、Grafana、Pyroscope、Elasticsearch

## 适用场景

- 排查云原生环境中的 CPU idle 下降、I/O 激增等性能抖动
- 对操作系统与应用做 CPU/内存/I/O/锁的持续性能剖析
- 通过 MCP 让 AI agent 查询内核指标与调查故障
- 监控 GPU/NPU 异构计算环境的系统状态

## 场景标签

 · 领域:系统运维/可观测性

## 证据(README 行号)

> L24: **HUATUO**, named after Hua Tuo, a legendary physician in ancient China, is a cloud-native OS observability project
> L39: HUATUO exposes kernel telemetry through Model Context Protocol (MCP).

## 星数曲线

```mermaid
xychart-beta
    title "ccfos/huatuo 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1154 --> 1163
    line [1155, 1156, 1157, 1158, 1157, 1160, 1159, 1157, 1160, 1161, 1162, 1162]
```

2026-12-04 1,155 → 2027-01-02 1,162（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a64874018cb8` · [字段定义](../../DATASET.md)*
