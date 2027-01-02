# vllm-project/semantic-router

⭐ 7,076 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/semantic-router) · [官网](https://vllm-sr.ai) · 组织维护

**为多模型提供统一 API 的可编程语义路由决策层**

vLLM Semantic Router 是面向模型与算力的可编程决策层：为 agent 框架提供单一 API，按策略在多个配置后端（本地、私有、云端）间选择或组合模型，支持设置质量、延迟、成本优先级并约束调用位置。独立模式下 Router 直接提供推理 API，可在 CPU 上运行其内置决策模型；通过 `vllm-sr connect` 将编码 agent 接入同一网关。提供安装脚本与 pip/uv 安装途径，附 Recipe Lab 用于构建路由配方并在评分任务上评估变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API 覆盖多个模型后端，按策略选择或组合模型
- 独立模式下直接提供推理 API，内置决策模型可在 CPU 运行
- vllm-sr connect 将编码 agent 接入同一网关
- Recipe Lab 支持构建路由配方并评估

## 适用场景

- 让 agent 框架通过一个 API 访问多个模型后端
- 按质量、延迟、成本优先级在不同模型间路由调用
- 将模型调用约束在批准的本地/私有/云位置
- 为自有模型对构建并评估路由配方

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6570 --> 7122
    line [6616, 6630, 6634, 6644, 6653, 6676, 6682, 6688, 6698, 6705, 6713, 6724, 6746, 6768, 6784, 6801, 6835, 6860, 6880, 6902, 6926, 6944, 6961, 7024, 7051, 7076, 7076]
```

2026-12-04 6,616 → 2027-01-02 7,076（+460）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bc525e792baf` · [字段定义](../../DATASET.md)*
