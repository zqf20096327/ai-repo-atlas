# raids-lab/crater

⭐ 586 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/raids-lab/crater) · [官网](https://raids-lab.github.io/crater/en/) · 组织维护 · 中文 README

**面向共享 GPU 集群的 Kubernetes 原生 AI 训练与推理平台**

基于 Kubernetes 与 Volcano 构建的控制平面，用于运营多人共享的 GPU 集群：管理用户、账户、队列、配额与审批，提交和治理训练/推理等 AI 工作负载，提供 Jupyter/WebIDE 交互开发环境、作业模板、数据集/模型/镜像资产管理以及 Grafana 指标与日志观测。通过 Web 控制台、CLI、HTTP API 与面向 agent 的命令技能操作，支持 NVIDIA GPU、国产加速卡与 vGPU 类资源的异构调度。部署依赖运行中的 Kubernetes 集群、kubectl 与 Helm v3，以 Apache 2.0 许可发布。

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

- 多租户治理：用户、账户、队列、配额、审批与资源可见性
- 基于 Kubernetes 与 Volcano 的队列准入与优先级调度
- LLM 快速部署模板、推理网关与训练/推理资源治理
- Web、CLI、HTTP API 与 agent 命令技能多种操作接口

## 适用场景

- 高校与科研院所共享 GPU 集群的多团队配额管理
- 课程教学场景的作业模板与网页端任务提交
- 企业内部 LLM 微调与推理服务的统一部署运维

## 场景标签

`科研工具` `教程课程` `微调` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L37: **Crater** is a Kubernetes-native platform for operating shared AI computing clusters. It helps organizations manag
> L39: Crater is designed for environments where different teams and workloads share the same GPU cluster: long-running tr
> L99:  ☸️ Kubernetes-Native Deployment

## 星数曲线

```mermaid
xychart-beta
    title "raids-lab/crater 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-14"]
    y-axis "stars" 575 --> 587
    line [576, 578, 579, 578, 580, 581, 582, 583, 584, 585, 586, 586]
```

2026-11-15 576 → 2026-12-14 586（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f7e340a90752` · [字段定义](../../DATASET.md)*
