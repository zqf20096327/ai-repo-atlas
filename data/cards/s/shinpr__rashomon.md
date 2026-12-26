# shinpr/rashomon

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shinpr/rashomon) · 个人维护 · 中文 README

**对 skill 与 prompt 做盲评 A/B 对比的 Claude Code 插件**

以 Claude Code 插件形式提供的评测工具：将同一任务在基线版本与修改版本下分别运行，评估者在不知晓版本来源的情况下对比结果，输出 ship/revise/reject 等Recommendation。机制包括 Git worktree 隔离执行、多轮配对试验、四类变更分类（结构/上下文/表达/方差）。支持评测新 skill、skill 修订与 prompt 优化，Codex 插件仅含 prompt-optimization。需 Python 3 与 Git 2.5+。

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

- 盲评 A/B 对比：评估者先判质量再看版本归属
- Git worktree 隔离执行与重复配对试验
- 输出 ship/revise/reject 与四级评级报告
- 变更四分类区分真实改进与模型方差

## 适用场景

- 发布 skill 前验证其是否改善 agent 行为
- 对比优化后的 prompt 与原版执行质量
- 评估 skill 修订是否构成实质改进

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Find out whether a skill improves agent behavior before you ship it.**
> L14: Rashomon tests that possibility. It runs the same task under a baseline and a changed version, then compares the re
> L18: Rashomon is a Claude Code plugin. Skill evaluation requires Python 3 and Git 2.5 or later.

## 星数曲线

```mermaid
xychart-beta
    title "shinpr/rashomon 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b22ed46b0b0b` · [字段定义](../../DATASET.md)*
