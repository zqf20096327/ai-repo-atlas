# footprintjs/agentfootprint

⭐ 22 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/footprintjs/agentfootprint) · [官网](https://agentfootprint.dev/) · 个人维护

**为 AI agent 提供执行记录与答案校验的 TypeScript 框架**

基于 FootprintJS 执行溯源的 TypeScript agent 框架：运行时将上下文、工具调用、结果与决策记录为关联记录，工具可声明缺失、覆盖范围与时间边界，答案校验按应用自定规则在交付前比对候选回答，Enforce 模式可扣留未通过或未验证的回答。支持技能、记忆、RAG、编排等上下文注入（三槽位×四触发器抽象），并可回放执行记录排查失败。Quick start 离线可跑、无需 API key，用 mock provider 演示接线。部分能力（如 negativeClaims）处于未度量状态，未启用基准门槛。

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

- 执行溯源记录：上下文、工具调用、结果与决策形成关联记录，支持回放排查
- 可配置答案校验：Enforce 模式扣留失败/未验证回答，observe 模式仅记录
- 上下文注入抽象：3 个 LLM 槽位 × 4 种触发器 × N 种 flavor
- 工具返回三助手 describedResult/coverage/absent，将证据边界随答案传递

## 适用场景

- 构建需要答案可溯源、可审计的 agent 应用
- 排查 agent 运行失败时回放执行记录
- 在交付前拦截证据不支持的模型回答
- 用注入抽象统一管理 skills/RAG/memory 等上下文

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
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `37f6bd25b935` · [字段定义](../../DATASET.md)*
