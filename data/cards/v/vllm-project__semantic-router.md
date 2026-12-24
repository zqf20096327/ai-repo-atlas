# vllm-project/semantic-router

⭐ 6,902 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/semantic-router) · [官网](https://vllm-sr.ai) · 组织维护

**给 agent 一个 API，在多模型间按策略路由的网关**

vLLM Semantic Router 是一个可编程的模型与算力决策层：为 agent 框架提供统一 API，按用户策略为每次调用选择或组合多个已配置后端（本地、私有或云端），并控制调用位置、质量/延迟/成本优先级。独立模式下路由器直接提供推理 API，内置决策模型可在 CPU 上运行；vllm-sr connect 可将编码类 agent 指向同一网关。提供 shell 安装脚本，pip/uv 及 agent 驱动安装见安装指南，v0.4 升级需按迁移指南操作。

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

- 统一 API 下按策略在多模型间选择或组合
- 跨本地、私有与云端的已配置后端路由
- 独立模式直接提供推理 API，内置决策模型可在 CPU 运行
- 提供 Recipe Lab 构建路由配方并在分级任务上评估

## 适用场景

- 为编码 agent 接入多后端模型网关
- 按质量、延迟与成本优先级调度模型调用
- 将调用限制在指定区域或私有算力内

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open, programmable decision layer for models and compute.
> L30: Give your agent harness one API for many models. vLLM Semantic Router selects or combines models for each call, gui
> L32: Your harness keeps the agent loop, tools, and task state. The Router chooses among configured backends across local

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/semantic-router 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6487 --> 6915
    line [6522, 6531, 6536, 6550, 6566, 6582, 6596, 6607, 6616, 6630, 6634, 6644, 6653, 6676, 6682, 6688, 6698, 6705, 6713, 6724, 6746, 6768, 6784, 6801, 6835, 6860, 6880]
```

2026-11-25 6,522 → 2026-12-24 6,880（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b7b01ace010c` · [字段定义](../../DATASET.md)*
