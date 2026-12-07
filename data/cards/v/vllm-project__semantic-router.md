# vllm-project/semantic-router

⭐ 6,644 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/vllm-project/semantic-router) · [官网](https://vllm-sr.ai) · 组织维护

**为智能体提供多模型统一 API 的可编程推理路由网关**

vLLM Semantic Router 定位为面向模型与算力的可编程决策层：智能体框架保留循环、工具与任务状态，路由器按用户策略在多个已配置后端（本地、私有、云）之间为每次调用选择或组合模型。独立模式下路由器直接提供推理 API，内置决策模型可在 CPU 上运行；`vllm-sr connect` 可将编码智能体接入同一网关。通过 shell 脚本安装，另提供 pip/uv 安装途径；v0.5 升级需按迁移指南操作。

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

- 为智能体框架提供面向多模型的统一 API
- 在本地、私有与云端后端间按策略选择或组合模型
- 独立模式直接提供推理 API，内置决策模型可在 CPU 运行
- `vllm-sr connect` 将编码智能体指向同一网关

## 适用场景

- 让智能体框架在多个模型后端间按任务自动路由
- 按质量、延迟、成本优先级管理模型调用
- 将调用限制在指定区域内的算力位置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: Give your agent harness one API for many models. vLLM Semantic Router selects or combines models for each call, gui
> L31: Your harness keeps the agent loop, tools, and task state. The Router chooses among configured backends across local
> L33: In standalone mode, the Router serves the inference API directly and can run its built-in decision model on a CPU. 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/semantic-router 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 6213 --> 6683
    line [6252, 6421, 6445, 6453, 6458, 6471, 6475, 6479, 6488, 6494, 6504, 6511, 6514, 6515, 6518, 6522, 6531, 6536, 6550, 6566, 6582, 6596, 6607, 6616, 6630, 6634, 6644]
```

2026-11-07 6,252 → 2026-12-07 6,644（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1efa9569240f` · [字段定义](../../DATASET.md)*
