# shinpr/rashomon

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shinpr/rashomon) · 个人维护 · 中文 README

**为 Claude Code 用户提供 skill/prompt 盲评 A/B 对比的评测插件**

以 Claude Code 插件形式安装的评测工具：对同一任务在基线版本与修改版本下运行配对试验，评估者在不知晓版本归属的情况下盲评输出，报告 skill 的 ship/revise/reject 建议、prompt 的优化决策与 A-E 分级。机制包括 Git worktree 隔离执行、重复配对试验、四类变更分类（结构/上下文/表达/方差）。评测工作流仅限 Claude Code；Codex 与 Antigravity CLI 仅提供独立的 prompt-optimization 插件。依赖 Git 2.5+ 与 Python 3。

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

- 基线与修改版本的盲评配对对比，输出 ship/revise/reject 建议
- Git worktree 隔离执行与多次配对试验降低偶然结果影响
- 四类变更分类区分真实改进与正常模型方差
- 同时覆盖新建 skill、更新 skill 与 prompt 优化三种评测

## 适用场景

- 发布前验证新 skill 是否真的改善 agent 行为
- 判断 skill 修订版本是否优于旧版本
- 评估 prompt 优化是否改变执行质量

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: Rashomon tests that possibility. It runs the same task under a baseline and a changed version, then compares the re
> L18: Rashomon is a Claude Code plugin. Skill evaluation requires Python 3 and Git 2.5 or later.
> L66: The comparison focuses on observable results: correctness, completeness, constraint handling, and behavioral differ

## 星数曲线

```mermaid
xychart-beta
    title "shinpr/rashomon 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-30 21 → 2026-12-29 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5d1be4f7036a` · [字段定义](../../DATASET.md)*
