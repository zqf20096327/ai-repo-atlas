# quackr-systems/rubber-duck

⭐ 10 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/quackr-systems/rubber-duck) · 组织维护

**面向开发者的苏格拉底式编码助手技能包，提升决策质量**

Rubber Duck 是一组可安装到 Claude Code、GitHub Copilot、OpenCode 等编码代理中的 agent 与 16 个 skills（12 默认 + 4 extras），核心机制为：先澄清提问再行动、阶段化文件数上限（6/4/2）限定变更范围、所有修改动作须经 "approve" 审批门、风险优先的审查流程。安装方式为 npx skills add 或 bash/PowerShell 安装脚本，可选 --extras、--session-hook 与 sync-latest 更新助手。README 声明其提供的是指令与脚本，LLM 仍可能越过约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个 skills 按路由名（duck-design/patch/review/triage 等）调用或经 quack 路由
- 阶段化变更上限：stubs 6 文件、wiring 4、实现 2，逐阶段约束 diff
- 每个修改动作停止在显式 approve 审批门
- 支持项目级/全局安装及 sync-latest 版本同步助手

## 适用场景

- 在编码代理执行修改前强制澄清范围并审批
- 用 duck-review 做风险优先的代码审查
- 需要把假设与设计决策显式化的开发流程

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L96:  A typical session walks one loop: plan, implement, revise, verify, ship. You stay in control at every step — scope
> L135: Replace `"<target>"` with one or more of: `opencode`, `copilot`, `claude` (comma-separated in quotes).
> L214: Rubber Duck packages 16 skills: 12 default + 4 extras, plus one manual-install easter egg.

## 星数曲线

```mermaid
xychart-beta
    title "quackr-systems/rubber-duck 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7c5646d6e2f0` · [字段定义](../../DATASET.md)*
