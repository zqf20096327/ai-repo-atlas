# chan4lk/specclaw

⭐ 15 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/chan4lk/specclaw) · [官网](https://chan4lk.github.io/specclaw/) · 个人维护

**Claude Code/Codex 的规格驱动开发插件：从想法到合并 PR**

以 Claude Code 与 Codex 插件市场形式分发的规格驱动开发（SDD）工作流：用户说一句 "I have a proposal" 后按 propose、plan、build、verify、pr 五个阶段推进变更，每个变更先在浏览器中打开低保真 mock 再写代码，并在仓库留下 .specclaw/ 过程记录。提供 lean（默认）与 full 两种流程、可选的 specclaw-bf 存量系统重建、specclaw-sync（GitHub/Azure DevOps/Jira 同步）等附加插件，以及默认关闭的教学模式（逐步解释构建过程并生成学习计划）。要求 Claude Code v2.1 或更高版本。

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

- 从想法到 PR 的五阶段生命周期（propose/plan/build/verify/pr）并在仓库保留记录
- 每个变更先产出可在浏览器打开的 mock，再进入编码
- 四个可按需安装的附加插件：重建、外部系统同步、扩展命令、仪表盘
- 可选教学模式：评估技术水平、生成学习计划与教学大纲

## 适用场景

- 用自然语言描述需求，让 agent 按流程生成规格与代码直到提交 PR
- 对遗留应用做分析、基线记录与重建
- 在团队 onboarding 或不熟悉的技术栈中边构建边学习

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Spec-driven development for Claude Code and Codex.** Turn a plain-English idea into merged, production-ready code 
> L33: |`specclaw`|The lifecycle: init, propose, plan, build, verify, pr, status, archive. In Claude Code it also runs a m

## 星数曲线

```mermaid
xychart-beta
    title "chan4lk/specclaw 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `47abf6ce5751` · [字段定义](../../DATASET.md)*
