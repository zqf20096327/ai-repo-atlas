# google/adk-go

⭐ 9,116 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google/adk-go) · [官网](https://google.github.io/adk-docs/) · 组织维护

**Go 语言的 AI Agent 开发框架工具包**

Agent Development Kit 的 Go 版本，代码优先的模块化框架，将软件工程原则应用于 Agent 构建：用 Go 定义 Agent 逻辑、工具与编排，支持多 Agent 组合、预置/自定义工具集成，可容器化部署到 Cloud Run 等云原生环境。针对 Gemini 优化但与模型无关。面向构建云原生 Agent 应用的 Go 开发者，需 Go 1.26.12+，通过 go get 引入。另有 Python/Java/Kotlin/TypeScript 版本。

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

- 代码优先：直接在 Go 中定义 Agent 逻辑、工具与编排
- 模块化多 Agent 系统组合
- 模型无关、部署无关，兼容其他框架
- 提供 llms.txt 机器可读文档供编码 Agent 使用

## 适用场景

- 用 Go 构建云原生 Agent 应用
- 组合多个专用 Agent 构建复杂工作流
- 让编码 Agent 参考 ADK 文档生成 Agent 代码

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11:  An open-source, code-first Go toolkit for building, evaluating, and deploying sophisticated AI agents with flexibi
> L24: Agent Development Kit (ADK) is a flexible and modular framework that applies software development principles to AI 

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-go 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8978 --> 9128
    line [8990, 8999, 9012, 9018, 9020, 9023, 9027, 9031, 9034, 9038, 9044, 9048, 9050, 9059, 9070, 9078, 9079, 9085, 9089, 9093, 9096, 9099, 9103, 9105, 9107, 9112, 9116]
```

2026-11-24 8,990 → 2026-12-23 9,116（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0608468695a5` · [字段定义](../../DATASET.md)*
