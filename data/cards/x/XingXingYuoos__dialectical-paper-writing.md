# XingXingYuoos/dialectical-paper-writing

⭐ 11 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/XingXingYuoos/dialectical-paper-writing) · 个人维护 · 中文 README

**科研论文写作的 Agent Skill：诊断论证漏洞并指导改写**

以 SKILL.md 形式分发的 Agent 技能，面向科研作者与评审场景：先执行 Gate 0 真实需求否决，再按 GROUND/EXPLAIN/DISCRIMINATE 等六个环节诊断论文的问题—机制—实验—结论链条，区分 Significance 与 Soundness，附带预注册实验决策矩阵（HARD GO/PIVOT/KILL）、表格化 rebuttal 模板与 R/U/S/A 来源及证据状态双账本。支持中英双语与 LaTeX 核查。运行依赖 Codex、Claude Code 等 SKILL.md 兼容 agent，本身不含可执行程序。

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

- Gate 0 真实需求否决与六环节论证诊断流程
- 预注册实验决策矩阵（HARD GO / PIVOT / HARD KILL）与低成本快速证伪门槛
- 编号化（W1/Q1）非防御性 rebuttal 模板与 --strict-v2 校验模式
- R/U/S/A 来源标注与四级证据状态追踪

## 适用场景

- 投稿前诊断论文动机是否成立、实验是否支撑结论
- 根据评审意见生成结构化、带稿件定位的 rebuttal
- 按顶会摘要字数预算重写 Abstract 与 Related Work
- 中英互译论文文本并核查 LaTeX 命题一致性

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5:  An Agent Skill for value-first research diagnosis, pre-registered experiments, surgical top-venue prose, peer revie
> L31: Works with Codex, Claude Code, Antigravity, or any `SKILL.md`-compatible agent.
> L40: 2. Copy `skills/dialectical-paper-writing` into your agent's skills directory (for example `~/.codex/skills/`, `~/.

## 星数曲线

```mermaid
xychart-beta
    title "XingXingYuoos/dialectical-paper-writing 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-04 11 → 2026-12-08 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `101818e28f74` · [字段定义](../../DATASET.md)*
