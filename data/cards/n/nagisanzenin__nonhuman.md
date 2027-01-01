# nagisanzenin/nonhuman

⭐ 315 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/nagisanzenin/nonhuman) · 个人维护

**为编码 Agent 降低 token 成本的技能/规则包**

以 agent 技能形式分发的规则集，指导编码 Agent 批量执行工具调用、只读取相关代码、精简回复，以减少计费 token。README 报告在 16 个 SWE-Bench Pro Python 任务、六个模型上的成本对比，并给出成本换算公式与可复现脚本。安装覆盖 Claude Code 插件、AGENTS.md 合并、Antigravity 插件、Gemini CLI 扩展及多种编辑器规则文件路径。README 自述局限：任务仅来自三个仓库，每条件仅运行一次，仅 Opus 评估经过预注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以技能/规则文件形式适配 Claude Code、Codex、Antigravity、Gemini CLI 及多种编辑器
- 提供 verify.py 脚本，用 Python 标准库从公开 token 计数复算结果
- 给出缓存读写与输出加权的成本换算公式
- README 声明基准局限：仅 3 个仓库、单次运行、仅 Opus 预注册

## 适用场景

- 为 Claude Code 等 agent 安装降低计费 token 的行为规则
- 在自己的编码 agent 项目中合并 AGENTS.md 指令
- 复算或扩展基准，向社区排行榜提交结果

## 场景标签

`编码 Agent` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **nonhuman helps coding agents use fewer tokens.** The skill tells agents to batch tool calls, read only relevant co
> L30: ## Install
> L117: All six evaluations used the same **16 held-out Python tasks** from the SWE-Bench Pro hard split. Each task ran on

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nonhuman 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 121 --> 332
    line [138, 142, 145, 146, 149, 150, 151, 154, 168, 223, 268, 272, 287, 298, 306, 307, 308, 309, 310, 311, 312, 315, 315]
```

2026-12-03 138 → 2027-01-01 315（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8526305b2169` · [字段定义](../../DATASET.md)*
