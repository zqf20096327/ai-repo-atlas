# giuliocsr/better-prompt

⭐ 15 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/giuliocsr/better-prompt) · 个人维护

**Claude Code 技能：把粗略提示词改写为带验证的规格并执行**

单文件、无依赖的 Claude Code 技能：读取用户的粗略提示，先改写为含意图、约束、范围与验证标准的任务规格（约束逐字保留在 constraint ledger 中），再按规格执行并逐条给出满足证据，未完成项标注 NOT DONE。改写基于用户全局偏好（~/.claude/CLAUDE.md）、项目记忆与实时 MCP 工具清单。附带 152/159 组配对 A/B 基准脚本，评分采用字节比对与 grep 等确定性方法。也支持复制 SKILL.md 到其他 agent 或以 --no-run 仅输出改写后的提示词。README 说明在 haiku 级模型上测量，小任务耗时约 2.3 倍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改写前生成含意图/约束/验证标准的任务规格供确认
- constraint ledger 保证原提示词需求逐字保留
- 基于 CLAUDE.md、项目记忆与 MCP 工具清单做接地改写
- 确定性评分的配对 A/B 基准脚本，数据随仓库发布

## 适用场景

- 把随手写的开发任务提示词规范化后再执行
- 在 Claude Code 中验证提示词改写前后的故障率差异
- 让其他 agent 加载 SKILL.md 获得同样的提示词改写流程

## 场景标签

`提示工程` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: A single-file skill for Claude Code. MIT, no dependencies.
> L22: better-prompt rewrites your words into a real task spec first — what "done"

## 星数曲线

```mermaid
xychart-beta
    title "giuliocsr/better-prompt 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [14, 13, 14, 15, 15]
```

2026-12-10 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9ef6793a7a9a` · [字段定义](../../DATASET.md)*
