# marcusrbrown/systematic

⭐ 33 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/marcusrbrown/systematic) · [官网](https://fro.bot/systematic) · 个人维护

**为 OpenCode/Pi/Claude Code 提供结构化 AI 编程工作流的技能插件集**

面向 AI 编程工具的开源插件/技能包：将头脑风暴、规划、执行、评审四个阶段封装为结构化技能，引导 AI 按工程流程完成需求探索、实现规划与代码评审，并沉淀经验。包含 34 个内置技能与 45 个专用 agent（架构、安全、性能、设计、代码评审），在 OpenCode 上含编排器与五个角色 agent。同一内容通过三条原生安装路径运行于 OpenCode、Pi 与 Claude Code，也可用 npx skills 以纯内容形式供给其他 AI 工具。MIT 许可。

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

- brainstorm/plan/work/review 四阶段复合工程循环
- 34 个内置技能与 45 个专用 agent（含编排器）
- 一份内容源支持 OpenCode、Pi、Claude Code 三种宿主
- npx skills 提供可移植技能内容（仅内容，不注册工具）

## 适用场景

- 让 AI 编码助手按固定的规划-实现-评审流程完成功能开发
- 在多个 AI 编程工具间复用同一套工程技能与规范
- 给团队固化代码评审与安全/性能检查环节

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: Systematic is a compound-engineering loop: brainstorm, plan, work, review — each phase a structured skill that guid
> L20: The workflow runs on three harnesses from one source: OpenCode, Pi, and Claude Code. Each gets a native install pat

## 星数曲线

```mermaid
xychart-beta
    title "marcusrbrown/systematic 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 33, 33]
```

2026-11-20 29 → 2026-12-19 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d9b7b31b39f5` · [字段定义](../../DATASET.md)*
