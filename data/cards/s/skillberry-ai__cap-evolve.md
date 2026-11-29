# skillberry-ai/cap-evolve

⭐ 71 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/skillberry-ai/cap-evolve) · [官网](https://skillberry-ai.github.io/cap-evolve/) · 组织维护

**基于自有评测集优化 AI agent 提示词、工具与技能的 CLI**

开发者自带 agent 与评测集，cap-evolve 运行评估→诊断失败→提出修改→仅在显著超过保留验证集时接受→提交的循环，优化对象为系统提示词、工具代码、MCP 工具面、技能包与 agent harness，不改动模型权重。每个候选以 git commit 记录，带实时终端视图与浏览器 dashboard，展示成本、diff、血统与任务通过热力图。通过小适配器（三个必需方法）接入自有 agent，提供 JSONL/HuggingFace/tau2-bench/SWE-bench 等适配器模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 优化系统提示词、工具代码、MCP 工具面、技能包与 harness，可组合联合优化
- 验证集显著性门控（Δ > k·SE），测试集密封且只评分一次
- 每候选一个 git commit，dashboard 与终端同源于 events.jsonl
- toy_calc 零 API key 演示与多个适配器模板

## 适用场景

- 用已有的评测集优化自己 agent 的提示词与工具
- 为 agent 技能包（SKILL.md）做迭代优化
- 在 SWE-bench、tau2-bench 等基准上复现优化流程

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: **cap-evolve improves an AI agent's prompts, tools, and skills by learning from failed
> L37: - **Optimize more than prompts.** System prompts, executable **tool code**, MCP tool

## 星数曲线

```mermaid
xychart-beta
    title "skillberry-ai/cap-evolve 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-11-29"]
    y-axis "stars" 65 --> 72
    line [66, 67, 66, 69, 70, 71, 71]
```

2026-10-27 66 → 2026-11-29 71（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `590cce82dfc6` · [字段定义](../../DATASET.md)*
