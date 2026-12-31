# lealoth/Sibelium-cognitive-architecture

⭐ 17 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/lealoth/Sibelium-cognitive-architecture) · 个人维护

**开源认知架构：在消费级硬件上模拟人类认知的起点**

Sibelium 是一个开源认知架构，旨在消费级硬件上模拟人类认知，感知、解释、决策并执行。仓库提供 Minimum Viable Cognition（MVC）：前一版包含数十个模块导致上下文冲突，本版简化为三要素——清晰身份、低温度 JSON 决策的解释器（判定动作与语气）、以及负责生成最终回答的执行器。模型以实体 Nexus 自我标识，模块精简后推理调用次数减少、响应时间降低。以 Python 实现的架构起点定位，供构建认知智能体者使用。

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

- 两步流程：解释器输出动作与语气的 JSON，执行器生成最终回答
- 8B 模型以 Nexus 实体身份自我标识而非 LLM
- 设计原则为减少模块数，避免相互冲突的提示上下文
- 说明依赖 llama-cpp 与 Chroma（仓库描述）

## 适用场景

- 作为构建认知智能体的最小可行起点
- 在消费级硬件上运行具身份一致性的对话实体
- 研究简化架构下模型抽象推理与哲学式对话的表现

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4: Sibelium es una arquitectura cognitiva open-source diseñada para simular la cognición humana en hardware de consumo.
> L6: Este repositorio contiene el **Minimum Viable Cognition (MVC)**: una arquitectura radicalmente simplificada, diseñad

## 星数曲线

```mermaid
xychart-beta
    title "lealoth/Sibelium-cognitive-architecture 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-26", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9962d3db9c20` · [字段定义](../../DATASET.md)*
