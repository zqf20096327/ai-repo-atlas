# howl-anderson/agentsilex

⭐ 461 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/howl-anderson/agentsilex) · [官网](https://github.com/howl-anderson/agentsilex) · 个人维护

**给开发者的极简可读 agent 框架，核心约 300 行代码**

基于 LiteLLM 的极简 agent 框架，核心实现约 300 行可读代码，定位为可全透明阅读与修改的基础组件。提供 Agent/Runner/Session/@tool 抽象、工具调用、会话历史、多 Agent 路由（handoff）、Pydantic 结构化输出、流式响应、MCP 客户端、OpenTelemetry 追踪（兼容 Phoenix）与内置评测指标。可与 Google Tunix 集成，用同一份 Agent 定义做 GRPO 强化学习训练并用于生产。面向需要定制基础的公司、开发者、教学者与研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心约 300 行可读代码，无隐藏封装
- 基于 LiteLLM，一行代码切换 100+ 模型（OpenAI/Anthropic/Gemini/DeepSeek/Azure 等）
- MCP 客户端支持与 OpenTelemetry/Phoenix 追踪
- to_tunix() 将 Agent 定义接入 GRPO 强化学习训练与生产推理

## 适用场景

- 从零理解 agent 内部机制并按需定制自己的框架
- 教学 agent 概念的演示材料
- 原型验证新的 agent 架构
- 用强化学习训练 agent 的工具调用策略

## 场景标签

`Agent 框架` `多智能体` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L8: A transparent, minimal, and hackable agent framework for developers who want full control.
> L17: - **Minimal**: Core implementation in ~300 lines. You can read the entire codebase in one sitting.

## 星数曲线

```mermaid
xychart-beta
    title "howl-anderson/agentsilex 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 459 --> 462
    line [460, 461, 461]
```

2026-11-25 460 → 2026-12-24 461（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4531fbe65328` · [字段定义](../../DATASET.md)*
