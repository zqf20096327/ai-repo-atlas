# Eigenwise/atomic-agents

⭐ 6,380 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Eigenwise/atomic-agents) · [官网](https://eigenwise.github.io/atomic-agents/) · 个人维护

**模块化 Python 框架：开发者用原子组件构建 Agentic AI 应用**

基于 Instructor 与 Pydantic 的轻量级 Agentic AI 构建框架，以原子性为核心：agent、tool、context provider 均为单一职责、可复用、可组合的组件，通过输入/输出 schema 对齐实现链式编排。强调可控与可预测输出，逻辑全部用 Python 编写。附 Atomic Assembler CLI 下载工具、OpenTelemetry 可观测性支持，并为 AI 编码助手提供 AGENTS.md 与技能包。需 Python 3.12+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子化组件模型：agent/tool/context provider 单一职责、可组合
- 基于 Instructor 与 Pydantic 的 schema 驱动输入输出校验
- 每次 agent/tool 运行为 OpenTelemetry span，可接入多后端
- CLI Atomic Assembler 按需下载工具，附各自 schema 与测试

## 适用场景

- 用 Python 工程实践搭建可控可预测的 agent 管道
- 通过 schema 对齐串联 agent 与搜索/计算等工具
- 为 agent 应用接入 OpenTelemetry 监控与追踪

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Atomic Agents framework is designed around the concept of atomicity to be an extremely lightweight and modular 
> L29: Built on Instructor and Pydantic, it enables you to create AI applications with the same software engineering princ

## 星数曲线

```mermaid
xychart-beta
    title "Eigenwise/atomic-agents 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6347 --> 6383
    line [6350, 6352, 6353, 6354, 6353, 6356, 6357, 6361, 6363, 6365, 6364, 6368, 6370, 6372, 6374, 6375, 6378, 6379, 6380]
```

2026-12-02 6,350 → 2026-12-31 6,380（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8a78fe60c5b8` · [字段定义](../../DATASET.md)*
