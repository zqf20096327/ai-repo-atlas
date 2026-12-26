# footprintjs/agentfootprint

⭐ 22 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/footprintjs/agentfootprint) · [官网](https://agentfootprint.dev/) · 组织维护

**面向 agent 开发者的执行溯源记录与答案校验框架**

TypeScript 的 agent 框架，构建在 FootprintJS 执行溯源之上：运行时将上下文、工具调用、结果与决策记录为关联记录，工具可声明缺失、覆盖与时间边界，应用可配置答案校验规则（enforce 模式可拦截未验证答案），并支持回放调查与审查。上下文注入统一抽象为 Injection = slot × trigger × cache。通过 npm 安装，MIT 许可，快速上手可离线、无需 API key 运行。README 说明部分校验机制尚未随发布包提供或未经基准测量。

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

- 运行时将上下文、工具调用、结果与决策记录为关联执行记录
- 可配置答案校验：enforce 模式拦截失败或未验证的答案
- 工具返回 helper（describedResult/coverage/absent）声明证据边界
- 上下文注入统一为 Injection = slot × trigger × cache，含缓存标记

## 适用场景

- 审查 agent 回答所依据的执行证据并回放失败过程
- 在答案交付前按应用自定规则做校验
- 调试 agent 的工具调用与上下文注入行为

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An agent framework that compares the model's claims with what actually ran, during the run.
> L10:  Build with tools, skills, memory, RAG and orchestration; use that record for answer checks, debugging and review.
> L107: npm install agentfootprint footprintjs

## 星数曲线

```mermaid
xychart-beta
    title "footprintjs/agentfootprint 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2066269c32a0` · [字段定义](../../DATASET.md)*
