# NiceEval/NiceEval

⭐ 166 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/NiceEval/NiceEval) · [官网](https://www.niceeval.com/) · 组织维护 · 中文 README

**面向 agent 开发者的 TypeScript 评测框架：像写单测一样写评测**

NiceEval 是一个 TypeScript 评测框架，用户以单元测试风格定义“什么算正确”，通过 Adapter 连接被测系统（agent、LLM 应用），重复运行并打分，保留每次运行的对话、工具调用、文件改动、耗时与成本供比较。评测用例与被测对象（模型/提示词/Skill）分离，同一批用例可做对比实验；支持在 CI 中按阈值阻断变更。可在 Docker 或云沙箱中运行 Claude Code 等 coding agent 并用项目自身测试打分。本地运行，无需账号。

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

- TypeScript 定义评测，断言对话轮次、工具调用、文件改动等过程事实
- 评测用例与实验配置分离，可直接对比两个模型或提示词版本
- coding agent 在 Docker/云沙箱中以真实仓库任务运行，用项目测试评分
- 支持 CLI 查看结果与浏览器中浏览对话记录

## 适用场景

- 改提示词或换模型后重跑评测，检查通过率是否下降
- 在 CI 中当分数低于阈值时阻断合并
- 评估给 coding agent 添加的 Skill/Plugin 是否有效
- 为 LLM 游戏/社交应用评测发帖、回复等操作行为

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: NiceEval replaces guesswork with evidence. Its main focus is agents, but it can evaluate any LLM-powered applicatio
> L74: ## Why not just use DeepEval, LangFuse, or Braintrust?
> L104: - Coding agents: Claude Code, Codex, Bub, OpenCode, Hermes Agent, OpenClaw; Alma is planned

## 星数曲线

```mermaid
xychart-beta
    title "NiceEval/NiceEval 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 165 --> 168
    line [167, 166, 166]
```

2026-11-27 167 → 2026-12-26 166（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ff840350bd66` · [字段定义](../../DATASET.md)*
