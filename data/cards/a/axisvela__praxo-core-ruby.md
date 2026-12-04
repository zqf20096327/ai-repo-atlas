# axisvela/praxo-core-ruby

⭐ 3 · Ruby · MIT · 推送 2026-11-30 · [GitHub](https://github.com/axisvela/praxo-core-ruby) · [官网](https://axisvela.github.io/praxo-core/languages/ruby/) · 组织维护 · 中文 README

**给 Ruby 应用嵌入带策略与检查点的 agent 循环框架**

PRAXO-CORE 的 Ruby 实现：可嵌入 Ruby 应用的 MIT 许可 agent 框架，提供 agent 循环、工具注册与分发、策略钩子、类型化事件、内存、检查点、上下文预算、中间件与 JSON Schema 校验。适配 OpenAI 兼容端点、Anthropic 与 Gemini API，支持 SSE 流式、MCP stdio 客户端、人在回路（approve/edit/reject）决策与插件进程宿主。仅依赖 Ruby 标准库，Go 为参考实现，不承诺完全功能对齐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无依赖的 Ruby agent 循环，工具注册/分发与策略钩子
- OpenAI 兼容、Anthropic、Gemini 适配器，支持 SSE 流式
- 人在回路 approve/edit/reject/respond 决策与最终参数再授权
- 检查点、上下文预算、受限并行工具与运行级调用限额

## 适用场景

- 在现有 Ruby/Rails 应用中加入受治理的模型/工具循环
- 需要工具调用审批、编辑或拒绝等人在回路控制的场景
- 接入 OpenAI 兼容端点并需要流式与可取消的 agent 运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE is an embeddable, MIT-licensed agent framework. This gem is its
> L8: Use it when an existing Ruby application needs a governed model/tool loop
> L19: - OpenAI-compatible, Anthropic, and Gemini adapters with SSE streaming; stdio

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-ruby 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ae487a481d05` · [字段定义](../../DATASET.md)*
