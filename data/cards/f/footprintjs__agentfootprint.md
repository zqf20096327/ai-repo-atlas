# footprintjs/agentfootprint

⭐ 22 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/footprintjs/agentfootprint) · [官网](https://agentfootprint.dev/) · 组织维护

**让 AI agent 回答可对照执行记录核验的框架**

基于 FootprintJS 执行溯源的 TypeScript agent 框架：agent 运行时将上下文、工具调用、结果与决策记录为关联数据，工具可声明缺失、覆盖范围与时间边界，可选的答案校验按应用自定义规则在交付前比对候选回答，enforce 模式可扣留未通过的回答；同一份记录用于调试与运行回放。通过 npm 安装，内置 mock 提供者可离线运行，无 API key 即可启动；框架声明不验证模型内部推理，也不证明外部事实为真。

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

- 执行溯源：上下文、工具调用、结果与决策成为关联记录
- 答案校验按应用规则比对回答与证据，enforce 模式可扣留未验证回答
- 工具侧三助手：describedResult/coverage/absent 声明覆盖与缺失边界
- 上下文注入抽象：3 槽位 × 4 触发器 × N 味型，含 provider 缓存标记

## 适用场景

- 对 agent 回答的执行依据做审计与争议复核
- 工具返回空结果时让回答带上搜索范围与未覆盖声明
- 回放记录排查一次失败的 agent 执行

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `db431e005594` · [字段定义](../../DATASET.md)*
