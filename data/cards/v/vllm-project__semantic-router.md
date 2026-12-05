# vllm-project/semantic-router

⭐ 6,630 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/vllm-project/semantic-router) · [官网](https://vllm-sr.ai) · 组织维护

**为多模型智能体提供统一 API 的可编程路由决策层**

vLLM Semantic Router 定位为模型与算力之上的可编程决策层：为 agent harness 提供单一 API，按用户策略在多个已配置后端（本地、私有、云端）之间选择或组合模型，支持按质量、延迟、成本设置优先级，并可将调用限制在指定位置。harness 保留 agent 循环、工具与任务状态，Router 负责后端选择。安装提供 shell 脚本与 pip/uv 途径，另有浏览器内运行的 System Duo 在线试用与 Recipe Lab 用于构建路由配方和评估。项目还发布 Decision/Vela 系列路由模型，并有论文、白皮书与博客记录。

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

- 单一 API 接入多个模型后端，按策略选择或组合模型
- 跨本地、私有、云端算力的后端路由，可限定调用位置
- 支持质量、延迟、成本优先级配置
- 发布 Decision/Vela 系列开放路由模型与 Recipe Lab 评估工具

## 适用场景

- 智能体应用需在多个模型间按任务动态路由
- 需要按延迟/成本/质量策略调度推理后端
- 企业需将模型调用限制在指定部署位置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open, programmable decision layer for models and compute.
> L29: Give your agent harness one API for many models. vLLM Semantic Router selects or combines models for each call, gui
> L31: Your harness keeps the agent loop, tools, and task state. The Router chooses among configured backends across local

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/semantic-router 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 6215 --> 6667
    line [6361, 6252, 6421, 6445, 6453, 6458, 6471, 6475, 6479, 6488, 6494, 6504, 6511, 6514, 6515, 6518, 6522, 6531, 6536, 6550, 6566, 6582, 6596, 6607, 6616, 6630]
```

2026-11-02 6,361 → 2026-12-05 6,630（+269）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `487b08b4ee20` · [字段定义](../../DATASET.md)*
