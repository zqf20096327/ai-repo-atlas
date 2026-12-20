# Eigenwise/atomic-agents

⭐ 6,370 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Eigenwise/atomic-agents) · [官网](https://eigenwise.github.io/atomic-agents/) · 个人维护

**模块化 Python 框架：构建 Agentic AI 管线与应用**

基于 Instructor 与 Pydantic 的轻量级 Agent 构建框架，以原子化组件（agent、tool、context provider）组织开发，强调单一职责、可复用、可组合与输入/输出 schema 对齐带来的可控性。提供 Context Providers 在运行时注入动态上下文、agent/tool 链式编排、OpenTelemetry 可观测性（Grafana/Sentry/Phoenix 等后端），以及内置 20 个工具的 Atomic Forge 与下载工具的 Atomic Assembler CLI。通过 pip 安装，附 16 个示例（chatbot、RAG、深度研究、多模态等），并为 AI 编码助手提供 AGENTS.md 与 agent skills。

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

- 原子化组件设计：agent/tool/context provider 单一职责、可组合、schema 对齐链式调用
- Context Providers 运行时注入动态上下文到系统提示词
- OpenTelemetry 全链路 span，兼容 Grafana/Sentry/Phoenix/Langfuse 等后端
- Atomic Forge 20 个工具 + Atomic Assembler CLI 按需下载，附带各工具独立测试

## 适用场景

- 用可复用组件搭建可控可预测的 Agentic 应用
- 实现 RAG 聊天机器人、网页搜索代理、深度研究等任务
- 为多模态信息抽取（如图像结构化识别）搭建管线
- 为 agent 与工具运行接入 OpenTelemetry 监控与追踪

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: The Atomic Agents framework is designed around the concept of atomicity to be an extremely lightweight and modular 
> L29: Built on Instructor and Pydantic, it enables you to create AI applications with the same software engineering princ
> L190: Every agent and tool run is an OpenTelemetry span. Works with any OpenTelemetry backend (Grafana, Sentry, Phoenix,

## 星数曲线

```mermaid
xychart-beta
    title "Eigenwise/atomic-agents 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6341 --> 6372
    line [6343, 6345, 6346, 6349, 6350, 6351, 6350, 6352, 6353, 6354, 6353, 6356, 6357, 6361, 6363, 6365, 6364, 6368, 6370]
```

2026-11-21 6,343 → 2026-12-20 6,370（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e35130c55f82` · [字段定义](../../DATASET.md)*
