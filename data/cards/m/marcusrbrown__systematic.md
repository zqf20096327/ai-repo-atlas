# marcusrbrown/systematic

⭐ 34 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/marcusrbrown/systematic) · [官网](https://fro.bot/systematic) · 个人维护

**为 OpenCode/Pi/Claude Code 提供工程化 AI 工作流的技能与 agent 插件**

一个复合工程循环插件：将 brainstorm、plan、work、review 四阶段封装为结构化技能，引导 AI 完成需求探索、实现规划、执行与代码评审，并沉淀经验。捆绑 34 个技能与 44 个专职 agent（架构/安全/性能/设计/评审），含编排器与角色 agent。同一份内容通过 npm 或 Claude plugin marketplace 安装到 OpenCode（v1.18.29+/v2.2.5+）、Pi、Claude Code 三种 harness，旧版 OpenCode 不支持；也可经 npx skills 输出纯内容供 Cursor、Copilot 等使用。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个捆绑技能与 44 个专职 agent（含编排器与 5 个角色 agent）
- brainstorm→plan→work→review 四阶段复合工程循环
- 同一源内容支持 OpenCode、Pi、Claude Code 三种 harness 原生安装
- npx skills 输出可移植技能内容（仅内容，无工具注册）

## 适用场景

- 让 AI 编码工具按团队流程完成规划、实现与评审
- 在多个 AI 编码 harness 间复用同一套工作流技能
- 为功能开发运行完整的 brainstorm/plan/work/review 循环

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: Systematic is a compound-engineering loop: brainstorm, plan, work, review — each phase a structured skill that guid
> L20: The workflow runs on three harnesses from one source: OpenCode, Pi, and Claude Code. Each gets a native install pat

## 星数曲线

```mermaid
xychart-beta
    title "marcusrbrown/systematic 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 27 --> 35
    line [28, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-13 28 → 2026-12-12 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf0d421f35f9` · [字段定义](../../DATASET.md)*
