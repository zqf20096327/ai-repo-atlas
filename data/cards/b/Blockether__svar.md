# Blockether/svar

⭐ 22 · Clojure · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Blockether/svar) · 个人维护

**Clojure 库：任意纯文本 LLM 输出解析为类型安全的 Clojure map**

受 BAML 启发的 Clojure 库，核心机制是让 LLM 产出纯文本后由 SAP 解析器（Java 实现）做后处理纠正——处理畸形 JSON、未加引号的键、尾逗号、markdown 块——因此不依赖提供商的结构化输出模式，本地小模型也可用。提供 spec DSL 定义输出形状、多提供商路由（断路器、成本预算、自动回退）、工具调用封装、OpenAI Codex 与 Anthropic 的有状态会话、prompt-cache 遥测。经 Clojars 分发，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAP 解析器后处理纠正，任何纯文本 LLM 均可产出验证过的 Clojure map
- 多提供商路由：断路器、成本预算、按优先级自动回退
- Spec DSL 定义输出形状（类型/枚举/可选字段/固定长度向量）
- 跨 OpenAI/Anthropic/Codex 线协议的工具调用封装与有状态会话

## 适用场景

- 在 Clojure 服务中让不支持 JSON mode 的模型稳定输出结构化数据
- 多提供商场景下按成本预算与故障回退路由 LLM 调用
- 构建需要工具调用的 agent 流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: JSON Schema is the de facto way to get structured output from LLMs — but it's incomplete. Union types have poor cro
> L18: SVAR takes a different approach: let the LLM produce plain text, then parse and correct the output post-step. This 
> L24: |**Router**|`make-router`, `router-stats`, `prompt-cache-status`, `reset-budget!`, `reset-provider!`|Multi-provider

## 星数曲线

```mermaid
xychart-beta
    title "Blockether/svar 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `23ab8dc768f6` · [字段定义](../../DATASET.md)*
