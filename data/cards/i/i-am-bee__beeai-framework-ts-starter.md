# i-am-bee/beeai-framework-ts-starter

⭐ 120 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/i-am-bee/beeai-framework-ts-starter) · 组织维护

**BeeAI Framework 的 TypeScript 快速起步模板**

一个让开发者快速上手 BeeAI Framework 的 TypeScript 项目模板：预置完整的工程配置（lint/format），提供运行 agent 的入口脚本，通过 Bee Code Interpreter（gRPC 服务）安全执行任意 Python 代码，并可通过 OpenInference Instrumentation 包对 agent 决策过程做可观测性追踪（可配合 Phoenix 查看 spans）。默认 LLM 提供方为本机 Ollama，其他提供方需安装对应包并在 .env 中配置。要求 Node.js 20+ 及 Docker/Rancher/Podman 容器环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Bee Code Interpreter（gRPC）安全执行任意 Python 代码
- OpenInference Instrumentation 提供 agent 决策的可观测性追踪，可配合 Phoenix 查看 spans
- 预置 TypeScript 工程配置（lint 与 formatting）
- 多 LLM 提供方可切换，默认为本机 Ollama

## 适用场景

- 快速创建一个基于 BeeAI Framework 的 agent 项目
- 让 agent 安全执行 Python 代码完成任务
- 对 agent 的内部决策做链路追踪与调试

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: This starter template lets you quickly start working with the BeeAI Framework in a second.
> L9: - 🔒 Safely execute an arbitrary Python Code via Bee Code Interpreter.
> L62: The Bee Code Interpreter is a gRPC service that an agent uses to execute an arbitrary Python code safely.

## 星数曲线

```mermaid
xychart-beta
    title "i-am-bee/beeai-framework-ts-starter 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 119 --> 121
    line [120, 120]
```

2026-11-13 120 → 2026-12-12 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `69fd8b19e23b` · [字段定义](../../DATASET.md)*
