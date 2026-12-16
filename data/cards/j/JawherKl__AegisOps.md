# JawherKl/AegisOps

⭐ 56 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/JawherKl/AegisOps) · 个人维护

**研究 LLM 辅助 DevOps 自动化的可复现实验平台**

作为博士论文的 artifact companion 开源，围绕 Aegis-CI、Aegis-Observe、Aegis-Heal 三个研究方向，提供标准化的故障注入（Chaos Mesh 三层分类与 ground-truth 标签）、Prometheus/Loki/Tempo/Grafana 全栈可观测性、可插拔 LLM 后端（本地 Ollama 推理）以及确定性事件 ID 与 schema 版本化数据集。当前处于 Phase 1 仪表化阶段：一键拉起 Kind 测试床、部署带 OpenTelemetry 的目标应用、统一遥测流采集 CLI 与故障注入已可用，基线 RCA agent 与评测框架处于规划中。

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

- Chaos Mesh 标准化故障注入并生成带 ground-truth 标签的 JSON 记录
- Prometheus/Loki/Tempo/Grafana 全栈可观测性，provisioning-first
- 可插拔 LLM 后端：Ollama 本地推理加前沿模型基线抽象接口
- make up 一键拉起三节点 Kind 测试床

## 适用场景

- 为 LLM 根因分析研究注入带标签的故障并评分
- 在受控环境中复现 DevOps agent 的诊断与修复实验
- 构建 CI 失败修复与自愈 Kubernetes 的基准测试

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L13: AegisOps is an **open, reproducible research testbed** for investigating how Large Language Models (LLMs) and class
> L17: - **Standardized failure injection** — Chaos Mesh with a three-tier taxonomy and ground-truth labels
> L30: > **Research context.** This repository is the artifact companion to a PhD thesis on AI-augmented DevOps automation

## 星数曲线

```mermaid
xychart-beta
    title "JawherKl/AegisOps 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-16"]
    y-axis "stars" 0 --> 61
    line [4, 11, 15, 30, 33, 56, 56]
```

2026-11-25 4 → 2026-12-16 56（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b2f0117094b4` · [字段定义](../../DATASET.md)*
