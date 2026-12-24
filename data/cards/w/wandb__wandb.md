# wandb/wandb

⭐ 11,395 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/wandb/wandb) · [官网](https://wandb.ai) · 组织维护

**ML 实验跟踪与模型管理平台，供训练调参开发者使用**

Weights & Biases 是机器学习实验跟踪与模型管理平台：通过 pip 安装 wandb 库，在训练脚本中调用 wandb.init() 记录超参数与指标，在网页端查看 accuracy/loss 等指标随训练步骤的变化。配套 Weave 工具套件用于 LLM 应用的跟踪、调试、评估与监控。支持与主流 ML 框架集成，提供云托管（多租户/专属云）与私有化部署三种托管方式。PR 仅限维护者提交，问题通过 GitHub Issues 反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后通过 wandb.init() 记录超参数、指标等实验数据
- Weave 套件跟踪、调试、评估、监控 LLM 应用
- 支持多租户云、专属云、自托管三种部署方式
- 与主流 ML 框架与库集成，支持实验跟踪与数据版本管理

## 适用场景

- 跟踪训练实验的超参数与指标变化
- 对 LLM 应用进行调试、评估与监控
- 在私有基础设施上部署实验管理平台
- 为数据集到生产模型的全流程做版本管理

## 场景标签

`MLOps` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Use W&B to build better models faster. Track and visualize all the pieces of your machine learning pipeline, from da
> L5: Building an LLM app? Track, debug, evaluate, and monitor LLM apps with Weave, our new suite of tools for GenAI.
> L17: Install W&B to track, visualize, and manage machine learning experiments of any size.

## 星数曲线

```mermaid
xychart-beta
    title "wandb/wandb 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11328 --> 11400
    line [11334, 11335, 11334, 11335, 11339, 11345, 11348, 11351, 11352, 11355, 11357, 11360, 11365, 11355, 11353, 11352, 11354, 11357, 11358, 11360, 11361, 11360, 11363, 11366, 11394, 11394]
```

2026-11-25 11,334 → 2026-12-24 11,394（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8247f3ca3a78` · [字段定义](../../DATASET.md)*
