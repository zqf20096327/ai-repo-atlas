# eulogik/fugusashi

⭐ 22 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/eulogik/fugusashi) · [官网](https://eulogik.github.io/fugusashi/) · 组织维护

**自托管的可审计 LLM 路由器与多智能体编排器**

开源 LLM 路由器和多智能体编排器：为每个 prompt 选择模型并生成自然语言路由解释，支持用户以自然语言反馈覆盖决策并形成训练数据。路由策略按优先级分为相似度路由（sentence-transformers）、成本路由与兜底路由；提供多智能体任务分解与 GRPO 风格强化学习，并支持带客户端级差分隐私的联邦路由学习。兼容 OpenAI API 格式，含实时路由可视化仪表盘。安装途径为 PyPI、Docker 或源码，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次路由决策附带自然语言解释与置信度，用户可用反馈覆盖并回填训练数据
- 三种路由策略：SimilarityRouter（反馈循环）、CostRouter、FallbackRouter
- 支持多实例联邦路由学习，含客户端级差分隐私，不共享数据
- 提供 OpenAI 兼容 API 与实时路由仪表盘

## 适用场景

- 在自建基础设施上路由多个模型以控制调用成本
- 需要查看并解释每次模型选择原因的部署
- 多个组织协作改进路由模型而不共享数据
- 通过自然语言反馈让路由器适配自身流量分布

## 场景标签

`多智能体` `模型网关` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L16: *Fugusashi* (Japanese: 不縛 — "unbound, unrestrained") is an open-source LLM router and multi-agent orchestrator. It 
> L150: 1. **SimilarityRouter** — Uses sentence-transformers to find similar past prompts and route to the model that work
> L203: OpenAI-compatible. Set `model: "auto"` for intelligent routing.

## 星数曲线

```mermaid
xychart-beta
    title "eulogik/fugusashi 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `04ed9a4b57a1` · [字段定义](../../DATASET.md)*
