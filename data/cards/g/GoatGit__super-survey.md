# GoatGit/super-survey

⭐ 81 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GoatGit/super-survey) · [官网]( https://github.com/GoatGit/super-survey) · 个人维护 · 中文 README

**面向 agent 的多轮证据型调研技能：把模糊问题变成分阶段研究报告**

以 SKILL.md 形式安装到 agent/Codex 技能目录的可复用调研技能，配套一个仅用 Python 标准库的 CLI。核心机制是分阶段工作流：重建目标函数与约束、证据计划、研究、头脑风暴、红队批判、综合、evolver 决策，逐阶段门槛解锁下一阶段，最终生成散文式 report.md。提供 quick/standard/deep 三档模式与证据注册表（sources/evidence/claims JSONL），由 check/check-final 校验证据引用与质量分门槛。支持中/英/日三语任务。限制：Python 3.9+，Node.js 仅可选 Skills CLI 安装需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分阶段多轮循环：evidence-plan→research→brainstorm→redteam→synthesis→evolve→report
- 证据注册表（sources.jsonl/evidence.jsonl/claims.jsonl）保证每条结论可溯源到来源
- quick/standard/deep 三档模式与质量分门槛（≥80/90/95）
- local-only/local-first/current-first/open 四种来源范围约定

## 适用场景

- 调研某个 AI 产品创意是否值得立项
- 做竞品与市场分析并输出带引用的报告
- 开源项目选型与技术可行性尽调
- 投资风格的深度尽调报告（deep 模式）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Super Survey is a general-purpose research skill for agents. It is not a domain-specific stock, product, or open-sou
> L11: The project is a concrete implementation of the paper Resisting AI Sycophancy in Open-Ended Research. The paper arg
> L56: - Python 3.9+ (the CLI runtime uses only the Python standard library).

## 星数曲线

```mermaid
xychart-beta
    title "GoatGit/super-survey 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 80 --> 93
    line [92, 91, 92, 85, 81, 81]
```

2026-11-26 92 → 2026-12-25 81（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0870179e8e7f` · [字段定义](../../DATASET.md)*
