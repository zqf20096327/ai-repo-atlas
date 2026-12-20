# google-deepmind/xmanager

⭐ 935 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google-deepmind/xmanager) · 组织维护

**打包、运行并跟踪机器学习实验的管理平台**

XManager 是 DeepMind 开源的机器学习实验管理框架，通过 Python 启动脚本（launch scripts）打包可执行件、提交作业并跟踪实验。流程分五步：创建实验、定义可执行规范、打包、定义超参网格、按资源需求添加作业。支持本地、Vertex AI、Kubernetes 三类执行器，作业可组合为 gang scheduling 的 JobGroup；云版客户端自 0.9.0 起拆分为独立的 xmanager-cloud 包。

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

- Python API 定义实验：可执行打包、超参数网格、资源需求与作业提交
- 支持 Local / Vertex AI / Kubernetes 三种执行器
- JobGroup 提供 gang scheduling，作业组同时调度
- 可执行规范可复用且平台无关（容器/二进制/Bazel 目标）

## 适用场景

- 批量启动不同超参组合的训练实验并统一跟踪
- 本地调试后将实验提交到 Vertex AI 或 Kubernetes 运行
- 管理需要同时调度多个作业的多机实验

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L24: XManager is a platform for packaging, running and keeping track of machine
> L26: on Google Cloud Platform (GCP). Interaction with
> L27: experiments is done via XManager's APIs through Python *launch scripts*. Check

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/xmanager 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-20"]
    y-axis "stars" 926 --> 936
    line [927, 928, 929, 928, 929, 930, 933, 934, 935, 935]
```

2026-11-21 927 → 2026-12-20 935（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1f03e048e059` · [字段定义](../../DATASET.md)*
