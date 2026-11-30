# skillberry-ai/cap-evolve

⭐ 71 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/skillberry-ai/cap-evolve) · [官网](https://skillberry-ai.github.io/cap-evolve/) · 组织维护

**用自有评测自动优化 agent 提示词、工具与技能的开发者工具**

cap-evolve 以 CLI 形式运行优化循环：评估 agent、诊断失败轨迹、提出对系统提示词/工具代码/MCP 工具面/技能包的修改，仅在通过 held-out 显著性门槛（Δ > k·SE）时保留候选，每个候选对应一次 git commit，输出 dashboard.html 与实时终端视图。提供 Claude Code 插件、多种 coding-agent host 的安装脚本与手动适配器三条接入路径；适配器仅需实现 tasks/run_target/score 三个方法。附带 toy_calc 零 API 示例及 tau2-bench、SkillsBench 等示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持联合优化系统提示词、工具代码、MCP 工具面与技能包
- val-only 显著性门槛 + 封存的 test split，test 仅评分一次
- 每个候选是一次 git commit，dashboard 展示成本/diff/血缘/热力图
- 适配器契约仅三个必需方法，并提供 JSONL/HuggingFace/tau2-bench 等模板

## 适用场景

- 用已有评测集自动迭代优化 agent 的提示词与技能包
- 对 SWE-bench、τ²-bench 等基准跑 held-out 验证的优化实验
- 通过 dashboard 审查每次技能修改的成本、diff 与回归情况

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: **cap-evolve improves an AI agent's prompts, tools, and skills by learning from failed
> L17: You bring the agent and the eval you already have. cap-evolve runs the loop — evaluate →
> L143: |**Another coding-agent host**|Codex, Gemini, opencode, Cursor, Droid, Copilot, Kimi, Pi, Antigravity, openclaw, I

## 星数曲线

```mermaid
xychart-beta
    title "skillberry-ai/cap-evolve 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-11-30"]
    y-axis "stars" 65 --> 72
    line [66, 67, 66, 69, 70, 71, 71]
```

2026-10-28 66 → 2026-11-30 71（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `abf33cbf4414` · [字段定义](../../DATASET.md)*
