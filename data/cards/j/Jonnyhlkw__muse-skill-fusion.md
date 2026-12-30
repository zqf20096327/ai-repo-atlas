# Jonnyhlkw/muse-skill-fusion

⭐ 20 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Jonnyhlkw/muse-skill-fusion) · 个人维护 · 中文 README

**为 agent 技能升级设卡的方法论：严格更好才替换，否则回滚**

以 SKILL.md 形式交付的技能/工具合并升级方法论与配套脚本：八步流水线（盘点、找现有方案、双门审计、隔离安装测试、包裹合并、三段验收、棘轮 keep/rollback、台账观察）加 15 个机器门（symbols/contract/diff-test/fuzz/sprt 等），每步决策带可复现证据；脚本为纯 Python 标准库实现。README 附合成实验与真实合并回放数据，并明确列出局限（差分测试不能证明旧版正确、风险评分为规则式等）。面向维护 agent 技能库的开发者。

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

- 15 个机器门 + 回滚演练 + 合并后观察窗口
- merge_gate.py 纯标准库、零依赖、静态门 1 秒内完成
- 预注册验收标准模板，先固定判据再测试
- 17 条失败模式库与真实合并案例

## 适用场景

- agent 技能库升级时防止能力回退
- 多人协作合并技能补丁时的机器验收
- 需要可复现证据的 keep/rollback 决策

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A merge-upgrade gate for AI agent skills and tools: a new tool first faces the old version head-to-head in isolation
> L19: Bailian's answer: an eight-step pipeline (inventory → find existing solutions → dual-gate audit → isolated install 
> L59: 1. Put `SKILL.md` in your agent's skill directory, or have your agent follow the pipeline in it.

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/muse-skill-fusion 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 4 --> 21
    line [5, 6, 10, 12, 13, 14, 17, 18, 19, 20, 20]
```

2026-12-12 5 → 2026-12-30 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ecb6a2bd3dae` · [字段定义](../../DATASET.md)*
