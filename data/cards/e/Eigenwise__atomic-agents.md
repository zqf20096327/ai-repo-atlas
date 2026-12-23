# Eigenwise/atomic-agents

⭐ 6,374 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Eigenwise/atomic-agents) · [官网](https://eigenwise.github.io/atomic-agents/) · 个人维护

**模块化 Python 框架：开发者以原子组件构建 Agentic AI 应用**

基于 Instructor 与 Pydantic 的轻量级 agent 构建框架，以原子化为设计原则：agent、tool、context provider 均为单一用途、可复用、可组合的组件，通过输入/输出 schema 对齐实现 agent 与工具的链式拼接。提供系统提示词、输入输出 schema、历史与 Context Provider 等组件结构，每次运行输出 OpenTelemetry span 以接入可观测后端。随 pip 安装附带 Atomic Assembler CLI，可按需下载 Atomic Forge 中的搜索、抓取、PDF 读取等工具，每个工具自带 schema、示例与测试。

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

- 原子化组件设计：单一用途、可复用、可组合，schema 对齐即可链式拼接
- Context Provider 在运行时向系统提示词注入动态上下文
- 每次 agent/tool 运行即 OpenTelemetry span，兼容 Grafana/Sentry/Phoenix/Langfuse 等
- Atomic Assembler CLI 按需下载工具，附 20 余个 Atomic Forge 工具

## 适用场景

- 用可控、schema 驱动的方式搭建多步骤 agent 流水线
- 构建 RAG 聊天机器人、网页搜索 agent、深度研究等应用
- 需要接入 Grafana/Datadog 等后端监控 agent 运行
- 为 AI 编码助手提供框架知识与脚手架

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Atomic Agents framework is designed around the concept of atomicity to be an extremely lightweight and modular 
> L29: Built on Instructor and Pydantic, it enables you to create AI applications with the same software engineering princ
> L191: Every agent and tool run is an OpenTelemetry span. Works with any OpenTelemetry backend (Grafana, Sentry, Phoenix,

## 星数曲线

```mermaid
xychart-beta
    title "Eigenwise/atomic-agents 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6343 --> 6376
    line [6345, 6346, 6349, 6350, 6351, 6350, 6352, 6353, 6354, 6353, 6356, 6357, 6361, 6363, 6365, 6364, 6368, 6370, 6372, 6374, 6374]
```

2026-11-24 6,345 → 2026-12-23 6,374（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5cc86fed115a` · [字段定义](../../DATASET.md)*
