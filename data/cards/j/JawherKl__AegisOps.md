# JawherKl/AegisOps

⭐ 74 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/JawherKl/AegisOps) · 个人维护

**面向科研人员的可复现 LLM+DevOps 自动化实验平台**

AegisOps 是一个开源可复现研究测试床，供研究者安全地评估 LLM 与传统 ML 在 DevOps 自动化中的诊断与修复能力。当前完成第一阶段（Instrumentation）：make up 一键拉起 Kind 集群与 Prometheus/Loki/Tempo/Grafana 观测栈，部署 Online Boutique 目标应用并经 OTEL 采集遥测，提供 TelemetryEvent 统一 schema 与 aegisops-collect CLI，以及基于 Chaos Mesh 的三级故障注入与 ground-truth JSON 记录；基线 RCA agent 与评测框架尚在路线图中。为 PhD 论文配套 artifact，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- make up 一键拉起 Kind 集群与完整可观测性栈（Prometheus/Loki/Tempo/Grafana）
- Chaos Mesh 三级故障注入分类与带 ground-truth 标签的 JSON 记录
- TelemetryEvent 统一遥测 schema 与 aegisops-collect CLI
- 可插拔 LLM 后端：Ollama 本地推理加抽象接口供前沿模型基线

## 适用场景

- 为 AIOps 论文构建可复现的故障诊断基准实验
- 在受控 Kubernetes 环境中注入故障并评估 RCA agent 准确率
- 对比本地 Ollama 与前沿模型在根因分析任务上的表现

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L13: AegisOps is an **open, reproducible research testbed** for investigating how Large Language Models (LLMs) and class
> L30: > **Research context.** This repository is the artifact companion to a PhD thesis on AI-augmented DevOps automation
> L149: |5. Baseline RCA agent|🔄 Next|Ollama-backed agentic loop over `TelemetryEvent` stream|

## 星数曲线

```mermaid
xychart-beta
    title "JawherKl/AegisOps 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 80
    line [11, 15, 30, 33, 56, 63, 74, 74]
```

2026-11-30 11 → 2026-12-29 74（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f87f232741a2` · [字段定义](../../DATASET.md)*
