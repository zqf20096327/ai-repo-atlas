# axisvela/praxo-core-lua

⭐ 3 · Lua · MIT · 推送 2026-11-30 · [GitHub](https://github.com/axisvela/praxo-core-lua) · [官网](https://axisvela.github.io/praxo-core/languages/lua/) · 组织维护 · 中文 README

**可嵌入的 Lua AI agent 框架：提供循环、工具、策略与检查点**

PRAXO-CORE 的 Lua 原生实现，以 LuaRocks 包发布。提供 agent 循环、工具注册与分发、策略钩子、类型化事件、记忆、检查点、上下文预算、中间件、JSON Schema 校验与人工审批（HITL）中断决策；内置 OpenAI 兼容、Anthropic、Gemini 三类模型适配器，支持 SSE 流式与 MCP 客户端。仅依赖 Lua 5.4 标准库，Core 本身不创建线程，凭据与持久状态由应用持有，Go 为参考实现、不完全功能对等。面向需要在既有宿主程序中嵌入 agent 能力的开发者。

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

- Lua 5.4 agent 循环：工具注册/分发、策略钩子、HITL 决策
- OpenAI 兼容/Anthropic/Gemini 适配器，支持 SSE 流式解析
- MCP 客户端、检查点、事件 sink、上下文预算与中间件
- 仅依赖 Lua 标准库，MIT 许可，无自有线程

## 适用场景

- 在既有 Lua 宿主程序中嵌入带工具调用的 agent
- 需要人工审批或修改工具调用的执行流程
- 为 agent 运行接入 OpenAI 兼容端点或流式输出
- 持久化检查点并恢复多轮会话

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE is an embeddable, MIT-licensed agent framework. This rock is its
> L4: native Lua Core: an agent loop with tool registration and dispatch, policy
> L43: - OpenAI-compatible, Anthropic, and Gemini adapters with SSE streaming.

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-lua 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fc017727f55d` · [字段定义](../../DATASET.md)*
