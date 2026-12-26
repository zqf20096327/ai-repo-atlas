# google/adk-python

⭐ 22,826 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/google/adk-python) · [官网](https://google.github.io/adk-docs/) · 组织维护

**面向开发者的代码优先 AI Agent 构建框架**

Google 开源的 Python 框架，以软件工程方式构建、评测与部署 AI Agent。核心机制包括图式工作流执行引擎（路由、循环、状态管理、human-in-the-loop）、多 Agent 层级组合、Task API 的 Agent 间委托、A2A 协议互操作，以及内置评测与 CLI/Web UI 调试工具。对 Gemini 优化但保持模型无关，提供部署到 Cloud Run、GKE、Agent Runtime 等多种路径，另支持 Java/Kotlin/Go/TypeScript 版本。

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

- 图式 Workflow Runtime 支持路由、fan-out/fan-in、循环、重试与状态管理
- Agent2Agent (A2A) 协议：暴露或调用远程 Agent
- 内置评测：对最终回复与逐步轨迹按测试用例打分
- 提供 adk create/run/web/eval/deploy 全套 CLI 与开发 UI

## 适用场景

- 用 Python 代码定义并编排多 Agent 协作系统
- 构建实时语音/音视频双向流式 Agent
- 本地调试评测后一键部署到 Cloud Run 或 GKE

## 场景标签

`Agent 框架` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12:  An open-source, code-first Python framework for building, evaluating, and deploying sophisticated AI agents with f
> L25: Agent Development Kit (ADK) is a flexible and modular framework that applies
> L28: tasks to complex systems. While optimized for Gemini, ADK is

## 星数曲线

```mermaid
xychart-beta
    title "google/adk-python 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 22319 --> 22872
    line [22365, 22382, 22410, 22440, 22459, 22479, 22507, 22542, 22562, 22578, 22593, 22609, 22624, 22627, 22639, 22650, 22665, 22681, 22699, 22721, 22729, 22747, 22771, 22794, 22805, 22813, 22826]
```

2026-11-27 22,365 → 2026-12-26 22,826（+461）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `42cee3e4f68a` · [字段定义](../../DATASET.md)*
