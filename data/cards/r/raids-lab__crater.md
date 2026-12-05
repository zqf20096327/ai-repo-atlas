# raids-lab/crater

⭐ 584 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/raids-lab/crater) · [官网](https://raids-lab.github.io/crater/en/) · 组织维护 · 中文 README

**给共享 GPU 集群团队提供 Kubernetes 原生 AI 训练推理管控平台**

Crater 是构建在 Kubernetes 与 Volcano 之上的共享 AI 集群控制平面，通过 Web 控制台、CLI、HTTP API 与 agent 命令技能管理用户/账户/队列/配额/审批，提交训练与服务工作负载，提供 Jupyter/WebIDE 交互环境、可复用作业模板、数据集/模型/镜像资产管理、Grafana 监控日志与 GPU 分析。面向高校、科研院所、企业 AI 团队等共享 GPU 场景，支持 NVIDIA GPU、国产加速卡与 vGPU 类资源，经 Helm 以 OCI chart 部署，前置要求为运行中的 Kubernetes 集群、kubectl 与 Helm v3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户治理：账户、队列、配额、审批与成本可见性
- 基于 Kubernetes/Volcano 的队列准入与优先级调度
- LLM 快速部署模板、推理网关与模型服务集成
- Web/CLI/HTTP API/agent 命令技能四种操作界面

## 适用场景

- 高校与科研院所多团队共享 GPU 集群的配额与调度管理
- LLM 微调与推理服务的快速部署与资源治理
- 课程实验与教学工作负载的 Web 端提交与公平访问
- 数据集准备与离线批处理流水线的托管运行

## 场景标签

`微调` `推理引擎` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L37: **Crater** is a Kubernetes-native platform for operating shared AI computing clusters. It helps organizations manag
> L39: Crater is designed for environments where different teams and workloads share the same GPU cluster: long-running tr
> L93:  ⌨️ Web, CLI &amp; Agent Interfaces

## 星数曲线

```mermaid
xychart-beta
    title "raids-lab/crater 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 568 --> 585
    line [572, 569, 574, 575, 576, 578, 579, 578, 580, 581, 582, 583, 584, 584]
```

2026-11-02 572 → 2026-12-05 584（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `403ac001c8dc` · [字段定义](../../DATASET.md)*
