# AnVITdev/math-exam-presenter

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AnVITdev/math-exam-presenter) · 个人维护

**面向高校数学题解的 Agent Skill，产出带书签的 XeLaTeX 试卷 PDF**

一个供 AI Agent 加载的技能包：按 SKILL.md 指令求解、用 SymPy/NumPy 独立验证计算与边界条件、按 100 分制自动评分脚本检查结构与严谨度，最终编译为带可点击目录与 PDF 书签的 XeLaTeX 试卷文档。使用前需将文件夹复制进 agent 的 skills 目录；编译依赖系统安装的 xelatex（MiKTeX 或 TeX Live）。面向需要在大学数学（微积分、线性代数）场景生成规范化题解文档的用户。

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

- 100 分制自动评分脚本 grade_presentation.py 检查结构与答案对齐
- 写最终解答前用 SymPy/NumPy 独立验证计算与边界情形
- 生成带可点击目录与侧栏 PDF 书签的 XeLaTeX 文档
- 五步工作流：从评分细则到编译验证

## 适用场景

- 为大学微积分、线性代数习题集生成规范题解 PDF
- 对 Markdown 题解按评分细则自动打分
- 验证生成的 PDF 书签是否完整可用

## 场景标签

 · 领域:教育/学术工具

## 证据(README 行号)

> L8: > **An AI Agent Skill for solving, verifying, grading, and compiling university-level mathematics problem sets into 
> L59: ├── SKILL.md                          # Core instructions for the AI Agent
> L77: Requires `xelatex` (MiKTeX or TeX Live):

## 星数曲线

```mermaid
xychart-beta
    title "AnVITdev/math-exam-presenter 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `bde65a36fc2e` · [字段定义](../../DATASET.md)*
