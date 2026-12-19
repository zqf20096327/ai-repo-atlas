# nagisanzenin/nonhuman

⭐ 272 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nagisanzenin/nonhuman) · 个人维护

**降低编码 agent token 消耗的技能/规则集**

一个面向编码 agent 的技能包（agent skill），通过规则让 agent 批量调用工具、只读取相关代码并缩短回复，以降低计费 token 成本。提供多种安装途径：Claude Code 插件、AGENTS.md 合并、Antigravity 插件、Gemini CLI 扩展，以及为 Cursor/Windsurf/Cline/Copilot/Kiro 提供规则文件路径。附带基于 SWE-Bench Pro 16 个 Python 任务的基准测试数据与成本换算公式，并提供 Python 脚本复核 Opus 结果。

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

- 通过规则约束 agent 行为降低 token 开销，基准报告各模型成本降幅 18–42%
- 支持 Claude Code 插件、AGENTS.md、Antigravity、Gemini CLI 等多种接入方式
- 为 Cursor/Windsurf/Cline/Copilot/Kiro 给出规则文件安装路径
- 提供 verify.py 脚本用 Python 标准库复算基准结果

## 适用场景

- 给团队的编码 agent 配置省 token 的行为规则
- 在多个编辑器/CLI agent 间统一代码产出风格约定
- 复核其发布的 token 成本基准数据

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: **nonhuman helps coding agents use fewer tokens.** The skill tells agents to batch tool calls, read only relevant co
> L20: ## Install
> L107: We ran each model on the same **16 held-out Python tasks** from the SWE-Bench Pro hard split. We tested each task 

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nonhuman 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 95 --> 288
    line [111, 138, 142, 145, 146, 149, 150, 151, 154, 168, 223, 268, 272]
```

2026-12-02 111 → 2026-12-19 272（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `552dc3534394` · [字段定义](../../DATASET.md)*
