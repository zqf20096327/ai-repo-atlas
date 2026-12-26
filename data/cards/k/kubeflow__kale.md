# kubeflow/kale

⭐ 710 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kubeflow/kale) · [官网](https://kale.kubeflow.org/) · 组织维护

**数据科学家把 Jupyter 笔记本一键转为 Kubeflow 流水线**

KALE（Kubeflow Automated pipeLines Engine）是 Kubeflow 旗下工具，用于简化 Kubeflow Pipelines 工作流的部署：用户在 Jupyter 笔记本单元格上打标签（imports/step/skip 等），Kale 分析代码、检测步骤间依赖，生成可直接部署的 KFP 流水线，无需学习 KFP SDK 或重写代码。以 JupyterLab 扩展和 CLI 两种形式提供，要求 Python 3.11+、Kubeflow Pipelines v2.16.0+ 与 Kubernetes 集群。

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

- 单元格打标签后一键生成并运行 Kubeflow 流水线
- 自动检测步骤间变量依赖，无需声明输入输出
- 提供 JupyterLab 扩展与 CLI 两种使用方式
- 同一笔记本用于开发与生产

## 适用场景

- 把已训练好的 notebook 模型部署为可调度的生产流水线
- 不学 KFP SDK 就能构建 ML pipeline
- 在 JupyterLab 中直接查看和运行流水线图

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L25: KALE (Kubeflow Automated pipeLines Engine) is a tool designed to simplify the deployment of Kubeflow Pipelines work
> L31: Tag your notebook cells with simple labels like `imports`, `step`, or `skip`. Kale analyzes your code, detects depe
> L41: ✅ requires no direct knowledge of KFP SDK

## 星数曲线

```mermaid
xychart-beta
    title "kubeflow/kale 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 706 --> 711
    line [707, 708, 709, 710, 709, 710, 710]
```

2026-11-27 707 → 2026-12-26 710（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `54e360d08b7b` · [字段定义](../../DATASET.md)*
