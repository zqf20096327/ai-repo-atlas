# google/adk-python

⭐ 22,899 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google/adk-python) · [官网](https://google.github.io/adk-docs/) · 组织维护

**面向开发者的 Python AI Agent 构建与部署框架**

Google 开源的 code-first Python 框架，用软件工程方式构建、评估、部署 AI agent。核心机制包括图执行的 Workflow Runtime、Agent/Task 间委托的 Task API、多 agent 层级组合、工具生态（预置工具、自定义函数、OpenAPI、MCP）、工具确认（HITL）、实时语音/音视频流 agent、A2A 协议互通，以及内置的响应与轨迹评估。对 Gemini 优化但声明 model-agnostic；提供 adk CLI 创建项目、本地运行/Web UI 调试，可部署到 Cloud Run、GKE、Agent Runtime 等环境。要求 Python 3.11+。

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

- 图执行引擎支持路由、fan-out/fan-in、循环、重试、状态管理与 human-in-the-loop
- 内置评估：对最终响应与逐步轨迹按测试用例评测
- 支持实时语音、音频、视频双向流 agent 与 A2A 协议
- 提供 adk CLI、开发用 Web UI 与 Docker/Cloud Run/GKE 部署命令

## 适用场景

- 用 Python 代码定义、编排多 agent 工作流并本地调试
- 对 agent 的回复与执行轨迹做测试用例评估
- 将 agent 容器化部署到 Cloud Run 或 Google Kubernetes Engine
- 通过 A2A 协议把 agent 暴露给其他 agent 调用

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12:  An open-source, code-first Python framework for building, evaluating, and deploying sophisticated AI agents with f
> L25: Agent Development Kit (ADK) is a flexible and modular framework that applies
> L26: software development principles to AI agent creation. It is designed to

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-python 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22437 --> 22941
    line [22479, 22507, 22542, 22562, 22578, 22593, 22609, 22624, 22627, 22639, 22650, 22665, 22681, 22699, 22721, 22729, 22747, 22771, 22794, 22805, 22813, 22826, 22840, 22854, 22881, 22893, 22899]
```

2026-12-03 22,479 → 2027-01-01 22,899（+420）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `67524428bad0` · [字段定义](../../DATASET.md)*
