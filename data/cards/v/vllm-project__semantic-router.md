# vllm-project/semantic-router

⭐ 6,926 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vllm-project/semantic-router) · [官网](https://vllm-sr.ai) · 组织维护

**为 agent 提供多模型统一 API 的可编程路由决策层**

vLLM Semantic Router 是一个可编程的模型与算力决策层：为 agent harness 提供一个 API 接入多个模型，按用户策略在每次调用时选择或组合模型，并在本地、私有云与云端后端之间路由。支持设置质量、延迟与成本优先级，独立模式下可直接提供推理 API 并在 CPU 上运行内置决策模型；提供 vllm-sr connect 将编码 agent 接入同一网关，Recipe Lab 用于构建路由配方并在分级任务上评估。安装方式为 shell 脚本，另支持 pip/uv。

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

- 为 agent harness 提供统一 API，按策略选择或组合多个模型
- 跨本地、私有与云端后端路由，可约束调用位置
- 独立模式可直接提供推理 API，内置决策模型可在 CPU 运行
- 提供 vllm-sr connect 接入编码 agent 与 Recipe Lab 配方评估

## 适用场景

- 让 agent 系统按任务在多个模型间自动路由
- 按质量、延迟、成本优先级管理模型调用
- 在边缘、私有云与云端之间控制推理调用位置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open, programmable decision layer for models and compute.
> L30: Give your agent harness one API for many models. vLLM Semantic Router selects or combines models for each call, gui
> L34: In standalone mode, the Router serves the inference API directly and can run its built-in decision model on a CPU. 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/semantic-router 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6497 --> 6965
    line [6536, 6550, 6566, 6582, 6596, 6607, 6616, 6630, 6634, 6644, 6653, 6676, 6682, 6688, 6698, 6705, 6713, 6724, 6746, 6768, 6784, 6801, 6835, 6860, 6880, 6902, 6926]
```

2026-11-27 6,536 → 2026-12-26 6,926（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `10f382fe28cc` · [字段定义](../../DATASET.md)*
