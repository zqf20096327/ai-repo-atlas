# google/adk-go

⭐ 9,085 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/google/adk-go) · [官网](https://google.github.io/adk-docs/) · 组织维护

**Go 开发者构建与部署 AI Agent 的代码优先工具包**

Google 开源的 Agent Development Kit（ADK）Go 版本，以代码优先方式定义 Agent 逻辑、工具与编排，支持模块化多 Agent 系统的组合设计，并覆盖构建、评估、部署流程。定位为灵活、模块化的框架，将软件工程原则应用于 Agent 开发；针对云原生场景（如 Google Cloud Run）支持容器化部署。要求 Go 1.26.11 或更高版本，通过 go get 引入项目，另提供面向 AI 编码代理的 llms.txt 文档索引。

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

- 代码优先：在 Go 中直接定义 Agent 逻辑、工具与编排
- 模块化多 Agent 系统设计
- 预置工具、自定义函数与现有工具集成
- 支持容器化部署，含 Google Cloud Run 支持

## 适用场景

- 用 Go 构建云原生 Agent 应用
- 组合多个专职 Agent 形成多 Agent 系统
- 将 Agent 容器化并部署到云端

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11:  An open-source, code-first Go toolkit for building, evaluating, and deploying sophisticated AI agents with flexibi
> L24: Agent Development Kit (ADK) is a flexible and modular framework that applies software development principles to AI 
> L38: ADK Go requires Go 1.26.11 or later (see go.mod).

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-go 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 8952 --> 9097
    line [8964, 8970, 8976, 8984, 8986, 8990, 8992, 8990, 8999, 9012, 9018, 9020, 9023, 9027, 9031, 9034, 9038, 9044, 9048, 9050, 9059, 9070, 9078, 9079, 9085]
```

2026-11-15 8,964 → 2026-12-14 9,085（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b90b8803d5be` · [字段定义](../../DATASET.md)*
