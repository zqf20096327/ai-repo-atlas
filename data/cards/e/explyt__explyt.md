# explyt/explyt

⭐ 25 · 推送 2026-12-03 · [GitHub](https://github.com/explyt/explyt) · [官网](https://explyt.ai) · 组织维护

**一套订阅提供开发者 AI 编程代理：JetBrains 插件、CLI 与兼容网关**

Explyt 是面向开发者的订阅制产品家族，包含四个入口：JetBrains 插件（在 IntelliJ 系列 IDE 中运行 Explyt 代理或以 ACP 协议接入 Claude Code、Codex 等代理）、终端 CLI（支持子代理、记忆、技能、MCP、hooks、模型路由）、OpenAI/Anthropic 兼容 API 网关（一个 URL 与 key 供 Claude Code、Cursor、Cline 等工具使用），以及计划中的桌面代理。按积分计费，提供每日 300 次的免费模型额度，另有面向团队的云与本地部署方案。本仓库是公开 issue 跟踪器，不含源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JetBrains 插件支持运行自有代理及 ACP 协议代理（Claude Code、Codex、OpenCode、Qwen Code、Gemini CLI）
- CLI 支持子代理、AGENTS.md、skills、MCP、hooks 与路由模型（autobalanced/autofrontier）
- 网关提供 OpenAI Chat Completions/Responses 与 Anthropic Messages 兼容接口
- 提供每日 300 次请求的免费模型额度与 $20/月起付费方案

## 适用场景

- 在 JetBrains IDE 中通过代理进行代码评审式交互与多任务并行编辑
- 在终端、服务器或 CI 中运行编程代理
- 用统一 API key 在 Claude Code、Cursor、Cline 等工具中消费多家模型
- 企业以云或本地部署方式统一管理与计费 AI 编程工具

## 场景标签

`编码 Agent` `代码审查` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Developer agents and top models on one subscription that costs less than the others.
> L31: |🔑|**Explyt Gateway**|One OpenAI- and Anthropic-compatible URL and key for Claude Code, Cursor, Cline, OpenCode and
> L38: AI agents inside your JetBrains IDE. Run the Explyt agent on your Explyt plan, or bring Claude Code, Codex, OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "explyt/explyt 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d80d4e7ee2f0` · [字段定义](../../DATASET.md)*
