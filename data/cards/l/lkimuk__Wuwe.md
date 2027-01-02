# lkimuk/Wuwe

⭐ 99 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/lkimuk/Wuwe) · 个人维护

**C++20 框架：在原生应用中构建可审计的有状态 AI agent**

Wuwe 是一个 C++20 框架，用于构建使用工具、有状态且可审计的 AI agent，面向原生应用、服务与命令行程序。模块涵盖模型访问与路由、类型化工具、Skills、Best-of-N 推理、规划、多 agent 协作、A2A 互操作、编排、记忆、RAG、护栏与评估、MCP、策略审批与审计。需 CMake 3.25+、Git、C++20 编译器与 vcpkg 从源码构建；另提供可选的 Qt 桌面 agent（Wuwe Runtime），其发行包与框架包分离。SQLite 知识索引用线性扫描而非 ANN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化：模型路由、工具、Skills、编排、记忆、RAG、护栏、审计可独立使用
- 支持 OpenAI-compatible、Anthropic、Gemini、Ollama 客户端与能力感知路由
- A2A 互操作与 MCP server/client/gateway
- 三平台（Windows/Linux/macOS）认证发布包与 CI

## 适用场景

- 在 C++ 原生应用或服务中嵌入 AI agent
- 构建需要审计与审批边界的多 agent 协作系统
- 为 agent 添加受控的 Python 子进程执行与工具调用

## 场景标签

`模型网关` `多智能体` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Wuwe is a C++20 framework for building tool-using, stateful, and auditable AI agents in native applications, servic
> L57: |Models and tools|OpenAI-compatible, Anthropic, Gemini, and Ollama clients; capability-aware model routing; token a

## 星数曲线

```mermaid
xychart-beta
    title "lkimuk/Wuwe 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 94 --> 100
    line [95, 96, 97, 98, 99, 99]
```

2026-12-03 95 → 2027-01-02 99（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fe41eaa5affe` · [字段定义](../../DATASET.md)*
