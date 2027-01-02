# monaccode/astromesh

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/monaccode/astromesh) · [官网](https://monaccode.github.io/astromesh/) · 个人维护

**面向开发者的多模型 AI agent 运行时，YAML 定义+编排部署**

开源 AI agent 运行时：以 YAML 或 Python（ADK）定义 agent，按角色路由到不同模型，内置 7 种多 agent 编排模式，部署为 REST/WebSocket API。围绕运行时提供 RAG 摄取与检索、语义/情景记忆、MCP 工具、输入输出护栏、人工审批写入、evals 与 OpenTelemetry 观测等组件；另有可视化构建器 Forge、云端部署 Orbit、多租户计费 Nexus 等部分闭源组件。Apache-2.0 许可，需 Python 3.12+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML/Python 两种方式定义 agent，路由到多模型并带回退
- 7 种内置多 agent 编排模式（ReAct、Plan & Execute、Supervisor 等）
- evals 以 *.eval.yaml 形式随 agent 存放，可接入构建失败
- 写入操作支持人工确认与 proposal 模式

## 适用场景

- 用 YAML 快速定义并跑起一个带工具和记忆的 agent
- 需要按成本或延迟在多模型间路由并带 fallback
- 搭建多租户 agent 托管并计量计费
- 为 agent 变更加 eval 门禁防止回归

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source runtime for AI agents, and everything around it.
> L5:  Describe an agent in YAML or Python. Astromesh runs it, routes it across models, gives it tools,
> L177: The layers underneath are the API, the runtime engine that loads agents from YAML, the core

## 星数曲线

```mermaid
xychart-beta
    title "monaccode/astromesh 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-04 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4eed3e769f8a` · [字段定义](../../DATASET.md)*
