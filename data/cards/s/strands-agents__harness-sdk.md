# strands-agents/harness-sdk

⭐ 9,408 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/strands-agents/harness-sdk) · [官网](http://strandsagents.com/) · 组织维护

**面向开发者的开源 AI agent 构建与运行 SDK**

以模型驱动方式构建和运行 AI agent 的开源 SDK，提供 Python、TypeScript、Rust 三种实现（Rust 为 developer preview）。monorepo 包含完整组装的 harness、底层 SDK、CLI、MCP server 与文档站点。SDK 内置 agent loop、生命周期控制（turn 限制、token 预算、取消）、工具与结构化输出、MCP、多 agent 模式、memory/sessions、流式输出、guardrails、tracing 与 evals，在用户进程内运行，无托管控制平面。默认模型后端为 Amazon Bedrock，需配置 AWS 凭据或换用其他 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python/TypeScript/Rust 三语言 SDK 与 create_harness() 快速组装入口
- 支持 Amazon Bedrock、Anthropic、OpenAI、Gemini、Ollama 等模型后端
- 内置 MCP、双向流式、多 agent 模式、guardrails、tracing 与 evals
- 提供 strands CLI 终端原型与面向编码 agent 的 MCP server

## 适用场景

- 在自有进程中构建生产级 AI agent 并端到端控制 agent loop
- 需要跨模型后端可移植的 agent 应用开发
- 通过 MCP 与 guardrails 接入工具并拦截校验 agent 行为

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: Strands Agents is an open-source SDK for building and running AI agents in Python, TypeScript and Rust (developer p
> L58: - **Model agnostic.** First-class support for Amazon Bedrock, Anthropic, OpenAI, and Gemini, plus many more provide

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/harness-sdk 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 8895 --> 9454
    line [8941, 9077, 9148, 9174, 9191, 9199, 9209, 9216, 9226, 9236, 9247, 9257, 9262, 9265, 9272, 9279, 9290, 9293, 9301, 9306, 9319, 9325, 9365, 9375, 9397, 9404, 9408]
```

2026-11-07 8,941 → 2026-12-07 9,408（+467）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f2edcf376159` · [字段定义](../../DATASET.md)*
