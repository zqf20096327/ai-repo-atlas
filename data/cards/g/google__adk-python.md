# google/adk-python

⭐ 22,681 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google/adk-python) · [官网](https://google.github.io/adk-docs/) · 组织维护

**面向开发者的 Python 代码优先 AI Agent 构建与部署框架**

Google 开源的 Agent Development Kit（ADK），以代码优先方式在 Python 中定义、评估与部署 AI Agent。核心机制包括：图执行的 Workflow 运行时（路由、fan-out/fan-in、循环、重试、状态管理、human-in-the-loop）、Agent 间任务委托的 Task API、多 Agent 层级组合、预构建/自定义/OpenAPI/MCP 工具接入。附 adk CLI（run/web/eval/deploy）、内置开发调试 Web UI 与评估集运行方式，可容器化部署到 Cloud Run。要求 Python 3.11+，以 Apache 2.0 许可发布，另有 Java/Kotlin/Go/TypeScript 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 63,430 位贡献者
- 涨星:近 1 天 **+14**(自 20261016 起算)
- 安装:pypi 包 `google-adk` 月下载 10,109,331
- 平台:— · 协议:MCP

## 能力要点

- 图执行的 Workflow 运行时，支持路由、循环、重试与 human-in-the-loop
- Task API 提供结构化的 Agent 间委托模式
- 工具生态覆盖预构建工具、自定义函数、OpenAPI 与 MCP
- adk CLI 支持本地运行、评估及 Docker/Cloud Run 部署

## 适用场景

- 用 Python 代码构建多 Agent 协作的应用
- 对 Agent 进行评估与调试后部署到云端
- 接入 MCP/OpenAPI 工具扩展 Agent 能力

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12:  An open-source, code-first Python framework for building, evaluating, and deploying sophisticated AI agents with f
> L25: Agent Development Kit (ADK) is a flexible and modular framework that applies
> L28: tasks to complex systems. While optimized for Gemini, ADK is model-agnostic,

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-python 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 22212 --> 22723
    line [22254, 22264, 22276, 22286, 22297, 22313, 22330, 22358, 22365, 22382, 22410, 22440, 22459, 22479, 22507, 22542, 22562, 22578, 22593, 22609, 22624, 22627, 22639, 22650, 22665, 22681]
```

2026-11-18 22,254 → 2026-12-17 22,681（+427）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0915dc779b7b` · [字段定义](../../DATASET.md)*
