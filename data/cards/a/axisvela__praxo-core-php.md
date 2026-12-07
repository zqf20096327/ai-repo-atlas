# axisvela/praxo-core-php

⭐ 3 · PHP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/axisvela/praxo-core-php) · [官网](https://axisvela.github.io/praxo-core/languages/php/) · 组织维护 · 中文 README

**给 PHP 应用内嵌的 AI agent 框架：策略、工具、事件与检查点**

PRAXO-CORE 的原生 PHP 实现，为已有 PHP 应用提供受治理的模型/工具循环而无需引入 Python 或 Go 旁路进程。核心机制包括 agent 循环、工具注册与分发、policy 钩子、人工审批（human-in-the-loop）中断决策、检查点持久化、类型化事件、内存、上下文预算与中间件。包内含 OpenAICompatible/Anthropic/Gemini 模型适配器、stdio MCP 客户端与事件接收器适配器，除 PHP 标准库外无其他依赖，需使用打了补丁的 PHP 版本运行。README 声明其不是 HTTP 用户代理、爬虫或托管 agent 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具调用、policy 钩子与 human-in-the-loop 审批决策
- 检查点持久化与多轮会话恢复
- OpenAICompatible/Anthropic/Gemini 三个模型适配器与 stdio MCP 客户端
- 流式输出：SSE 解析、碎片化工具调用重组与 provider 回退

## 适用场景

- 在 PHP 应用中嵌入带审批与策略管控的 agent 循环
- 通过 MCP 接入外部工具并持久化检查点
- 为 agent 事件接入外部事件接收器做观测

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE is an embeddable, MIT-licensed agent framework. This package is its
> L80: The Core implements all eleven vector groups: toolcall, jsonschema, plugin,
> L120: - `Praxo\Core\Adapters\OpenAICompatible` for OpenAI, DeepSeek, Kimi/Moonshot,

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-php 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3025f815ebb6` · [字段定义](../../DATASET.md)*
