# Eigenwise/atomic-agents

⭐ 6,374 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Eigenwise/atomic-agents) · [官网](https://eigenwise.github.io/atomic-agents/) · 个人维护

**给开发者用的模块化构建 Agentic AI 应用框架**

基于 Instructor 和 Pydantic 的轻量级 Python 框架，以原子化（单一职责、可复用、可组合）理念构建 Agentic AI 管线与应用。组件间通过对齐输入/输出 Schema 实现链式组合与替换，支持运行时注入动态上下文的 Context Providers。附 Atomic Assembler CLI 用于按需下载 Atomic Forge 工具集，每个 Agent/工具运行暴露为 OpenTelemetry span，并提供面向 Cursor、Claude Code 等编码助手的 AGENTS.md 与 agent skills。MIT 许可，pip 安装。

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

- 原子化组件模型：agent/tool/context provider 单一职责、可组合、可替换
- 通过对齐 input/output Schema 链接 agent 与工具
- Context Providers 在运行时向系统提示注入动态上下文
- OpenTelemetry 可观测性及 Atomic Forge 工具集（20+ 个）与 CLI

## 适用场景

- 按模块化方式搭建多组件协作的 LLM 应用管线
- 构建聊天机器人、RAG 问答、网页搜索 agent 等应用
- 用 CLI 按需挑选工具组件，避免引入无关依赖
- 为编码助手提供框架 API 知识以辅助开发

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Atomic Agents framework is designed around the concept of atomicity to be an extremely lightweight and modular 
> L29: Built on Instructor and Pydantic, it enables you to create AI applications with the same software engineering princ

## 星数曲线

```mermaid
xychart-beta
    title "Eigenwise/atomic-agents 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6343 --> 6376
    line [6345, 6346, 6349, 6350, 6351, 6350, 6352, 6353, 6354, 6353, 6356, 6357, 6361, 6363, 6365, 6364, 6368, 6370, 6372, 6374]
```

2026-11-23 6,345 → 2026-12-22 6,374（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `38a1af153ee8` · [字段定义](../../DATASET.md)*
