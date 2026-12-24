# mpaepper/llm_agents

⭐ 1,063 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mpaepper/llm_agents) · [官网](https://www.paepper.com/blog/posts/intelligent-agents-guided-by-llms/) · 个人维护

**从零实现的极简 LLM agent 库，用于理解 agent 原理**

一个小型 Python 库，用于构建由 LLM 控制的 agent，灵感来自 langchain，目标是以极少的代码量实现 agent 的核心部分。运行机制：提示词指导 agent 使用工具，agent 循环执行 Thought、Action、Observation；Thought 与 Action 由 LLM 生成，Observation 来自工具输出，循环直到得出最终答案。内置 Python REPL、Google 搜索、Hacker News 搜索三种工具，支持自定义工具。需设置 OPENAI_API_KEY 环境变量，通过 pip 安装本地依赖后运行脚本使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以少量代码从零实现 agent 核心机制（Thought/Action/Observation 循环）
- 内置 Python REPL、Google 搜索、Hacker News 搜索工具
- 支持构建自定义工具
- 提供 Python API（Agent/ChatLLM/Tool 类）

## 适用场景

- 学习和理解 LLM agent 的工作原理
- 在代码中运行一个简单的工具调用 agent 回答问题
- 基于该库构建自己的自定义工具

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Small library to build agents which are controlled by large language models (LLMs) which is heavily inspired by lang
> L18: * The agent runs in a loop of Thought, Action, Observation, Thought, ...

## 星数曲线

```mermaid
xychart-beta
    title "mpaepper/llm_agents 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1060 --> 1064
    line [1061, 1062, 1061, 1062, 1063, 1063]
```

2026-12-05 1,061 → 2026-12-24 1,063（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ce32c2655d4a` · [字段定义](../../DATASET.md)*
