# TangleML/tangle

⭐ 535 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/TangleML/tangle) · [官网](https://tangleml.com/) · 组织维护

**给 ML 从业者的可视化编排工具：搭建并运行 ML pipeline**

Tangle 是一个用于构建和运行机器学习实验与生产 pipeline 的 Web 应用：用户在可视化画布上拖拽组件、连接输入输出、提交执行并实时监控运行。后端由 API Server 与 Orchestrator 组成，通过可插拔 Launcher 在本地 Docker/Podman、本地 Kubernetes 或 Google Cloud GKE 上启动容器化任务；支持执行缓存复用、克隆运行快速迭代、ContainerSpec/component.yaml 组件格式，兼容 Vertex AI Pipelines 与 Kubeflow Pipelines。可在本地（Docker+uv）、HuggingFace Spaces 或 Google Cloud Shell 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化拖拽画布构建 pipeline，无需注册即可搭建
- 可插拔 Launcher：本地 Docker、本地 Kubernetes、Google Cloud GKE
- 执行缓存与复用，克隆历史运行快速迭代
- 兼容 Vertex AI Pipelines 与 Kubeflow Pipelines 的组件格式

## 适用场景

- 在画布上拖拽组件搭建 XGBoost 等训练 pipeline 并提交运行
- 在本地机器或云端编排带起止的批处理工作流
- 在 HuggingFace 上以多租户方式与团队共享 pipeline 运行记录

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L3: The Tangle system helps users create and run ML experiments and production pipelines.
> L126: A **pipeline system** like Tangle orchestrates containerized command-line programs.
> L153: The Orchestrator launches container tasks using a specified Launcher, communicating with it via abstract interface

## 星数曲线

```mermaid
xychart-beta
    title "TangleML/tangle 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 515 --> 536
    line [516, 518, 519, 520, 521, 522, 521, 524, 525, 527, 528, 530, 535, 535]
```

2026-12-03 516 → 2027-01-01 535（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `c43f0ac0a7a6` · [字段定义](../../DATASET.md)*
