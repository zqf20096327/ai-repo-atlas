# NiceEval/NiceEval

⭐ 167 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NiceEval/NiceEval) · [官网](https://www.niceeval.com/) · 组织维护 · 中文 README

**给 AI agent 写评测的 TypeScript 框架：像单元测试一样定义正确标准**

NiceEval 是一个面向 agent 的评测框架：用户在 TypeScript 中定义“什么算正确”（应调用的工具、回复应包含的内容、代码改动后测试是否通过），框架连接被测系统、反复运行并打分，保存每轮对话、工具调用、文件改动、耗时与成本供对比。评测用例与被测对象（Experiment）分离，可直接对比不同模型或提示词版本；coding agent 在 Docker 或云端沙箱中运行，按项目自身测试打分。支持 CI 阈值拦截，本地运行无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 评测用例与被测对象分离，同一用例可直接对比模型/提示词/Skill
- 对过程断言：多轮对话、工具调用、文件改动，无需先准备 golden dataset
- coding agent 在 Docker 或云端沙箱中以真实仓库任务打分
- 官方适配 Claude Code、Codex、OpenCode 及 AI SDK、LangGraph 等

## 适用场景

- 改提示词或换模型后回归验证 agent 是否变差
- 用 CI 阻断评分低于阈值的变更
- 评估一个 Skill/Plugin 对 coding agent 是否真有帮助
- 给 LLM 游戏、AI 社交应用的非对话式操作写评测

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: NiceEval replaces guesswork with evidence. Its main focus is agents, but it can evaluate any LLM-powered applicatio
> L74: ## Why not just use DeepEval, LangFuse, or Braintrust?

## 星数曲线

```mermaid
xychart-beta
    title "NiceEval/NiceEval 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-28", "2027-01-02"]
    y-axis "stars" 165 --> 168
    line [167, 166, 167, 167]
```

2026-12-04 167 → 2027-01-02 167（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db4123b66d69` · [字段定义](../../DATASET.md)*
