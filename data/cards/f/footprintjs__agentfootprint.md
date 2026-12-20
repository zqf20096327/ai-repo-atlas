# footprintjs/agentfootprint

⭐ 22 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/footprintjs/agentfootprint) · [官网](https://agentfootprint.dev/) · 组织维护

**面向开发者的 agent 框架：记录执行过程并校验回答证据**

TypeScript 编写的 agent 框架，构建于 FootprintJS 执行溯源之上：运行时记录上下文、工具调用、结果与决策为关联记录，支持配置式回答校验—— enforce 模式会暂存候选答案并扣留未通过或未验证的答案。上下文注入抽象为 slot×trigger×cache（3 个 LLM 槽位 × 4 种触发器 × N 种 flavor），使可观测性成为抽象的副产品。提供执行回放调试界面，npm 安装，MIT 许可，可离线运行且示例无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时记录 context、工具调用、结果与决策为关联执行记录
- 可配置回答校验：enforce 模式扣留未通过或未验证的答案
- 上下文注入统一抽象为 Injection = slot × trigger × cache（3 槽位 × 4 触发器）
- 执行记录支持调试与回放（Story Lens 界面）

## 适用场景

- 审计 agent 回答所依据的工具调用与证据边界
- 在交付前按规则校验并拦截无证据支撑的 agent 回答
- 调试与回放 agent 运行的执行轨迹

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An agent framework that compares the model's claims with what actually ran, during the run.
> L10:  Build with tools, skills, memory, RAG and orchestration; use that record for answer checks, debugging and review.
> L98: npm install agentfootprint footprintjs

## 星数曲线

```mermaid
xychart-beta
    title "footprintjs/agentfootprint 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-21 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `53dd85053e28` · [字段定义](../../DATASET.md)*
