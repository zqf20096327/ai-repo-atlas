# ITERFORM/Ariadne

⭐ 3 · C++ · 推送 2026-12-01 · [GitHub](https://github.com/ITERFORM/Ariadne) · [官网](https://mazemaker.online) · 个人维护

**C++20 原生 agent 运行框架：执行循环、上下文管理与外部记忆**

Ariadne 是用 C++20 编写的原生 agent harness，是 Python Daedalus agent 的移植与独立架构化版本。核心为 Agent::run 执行循环，围绕它提供上下文引擎（append 式 context tape、epoch 与水印驱动的 rebase、推理前缀复用）、知识路由（BM25F 检索本地技能目录）、经 MazeMaker 的外部长期记忆，以及带 cell-diff 渲染的终端 TUI 与 headless 可执行文件。通过 OpenAI 兼容端点与 MCP 工具通信，无需 Python 运行时；编译需 g++、Make、libcurl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制原生 C++20 实现，运行无需 Python 运行时
- context tape + epoch/watermark rebase 机制支持推理前缀复用
- 通过 MazeMaker 提供外部持久记忆与 BM25F 知识路由
- 运行时发现 MCP 工具，推理端点可替换

## 适用场景

- 在不依赖 Python 的环境下运行具备工具调用能力的 agent
- 需要控制上下文增长与推理前缀缓存复用的长任务 agent
- 为 agent 配置外部长期记忆与技能检索目录

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Ariadne is a native C++20 agent harness built around a deceptively simple idea:
> L26: - Live OpenAI-compatible inference.
> L322: Ariadne communicates with OpenAI-compatible inference endpoints.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b17e551bb4e6` · [字段定义](../../DATASET.md)*
