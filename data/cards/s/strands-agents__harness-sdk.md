# strands-agents/harness-sdk

⭐ 9,559 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/strands-agents/harness-sdk) · [官网](http://strandsagents.com/) · 组织维护

**Python/TypeScript/Rust 开源 AI agent 构建与运行 SDK**

Strands Agents 提供 model-driven 的 agent 构建方式：包含完整装配的 harness（create_harness() 一行调用）与可自主控制 agent loop、工具、模型提供方、memory、sessions 和 hooks 的 SDK。内置生命周期控制（轮次上限、token 预算、取消）、结构化输出、MCP、多 agent 模式、流式、guardrails、tracing 与 evals，运行在用户进程内、无托管控制面。支持 Python 3.10+、Node.js 22+ ESM、Rust 1.96+（后者为 developer preview）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- create_harness()/createHarness() 一行获得装配完成的 agent
- SDK 层可自控 agent loop、工具、model provider、memory、hooks
- 内置 MCP、多 agent 模式、结构化输出、流式与 tracing
- Python、TypeScript、Rust 三语言 SDK（Rust 为 developer preview）

## 适用场景

- 不想自己手写 agent loop，直接用装配好的 harness 搭建 agent
- 需要端到端控制 agent 的每一步（拦截、校验、重定向）
- 在多模型/多云之间保持代码不变并切换后端
- 为编码 agent 安装 Strands 插件辅助脚手架与工具开发

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L33: Strands Agents is an open-source SDK for building and running AI agents in Python, TypeScript and Rust (developer
> L63: |`strands-py/`|Python SDK: agent loop, model providers, tools (PyPI · releases)|
> L145: The Strands Harness SDK lets you go deeper and control every part of the agent: the loop, tools, model providers,

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/harness-sdk 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9251 --> 9587
    line [9279, 9290, 9293, 9301, 9306, 9319, 9325, 9365, 9375, 9397, 9404, 9408, 9424, 9436, 9451, 9463, 9468, 9473, 9489, 9494, 9510, 9519, 9532, 9541, 9555, 9559, 9559]
```

2026-11-25 9,279 → 2026-12-24 9,559（+280）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7a8e0a90a5cf` · [字段定义](../../DATASET.md)*
