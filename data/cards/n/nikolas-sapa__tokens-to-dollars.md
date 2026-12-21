# nikolas-sapa/tokens-to-dollars

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/nikolas-sapa/tokens-to-dollars) · 个人维护

**面向赏金猎人的 agentic 技能包：把 LLM token 花销转化为可提交的漏洞报告**

一个与运行时无关的技能包（SKILL.md）加 CLI，面向 bug bounty 场景：提供编排器、11 种漏洞打法手册、范围解析、去重检查、报告草稿、证据留存、授权门控等 10 个技能，以及抓取 6 个赏金平台范围数据、拉取 1 万+ 已披露报告语料、封装 subfinder/nuclei 等原子工具的数据层；内置 token 支出→发现→赏金的记账与评测（bountybench、误报率、注入防御）。人类负责最终提交，报告草稿带 ready-for-review / do-not-submit 等处置标记。Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个 SKILL.md 技能：编排、11 种漏洞打法、范围策略解析、去重、报告草稿、授权门控等
- token 支出→发现→赏金的记账仪表盘（$-per-intent、cost-per-finding）
- 接入 6 个赏金平台范围数据源与 10k+ 已披露报告语料（RAG/few-shot）
- 4 套评测：bountybench 金额映射基准、误报率、提示注入生存率、演练记分器

## 适用场景

- 让 agent 按目标赏金计划的 RoE 规则寻找并验证漏洞、生成可提交报告
- 追踪自己在赏金猎手上的 token 成本与实际赏金收益比
- 搭建多 agent 猎手时的防重复覆盖与提示注入防御

## 场景标签

`网络安全` `模型评测` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: An open, harness-agnostic skill-pack + CLI that turns agent token spend into
> L32: This repo is that layer, packaged as skills (`SKILL.md`, works in Devin /
> L51: |`token-ledger`|The scoreboard: $-per-intent spend → findings → payouts, cost-per-finding per technique/model|

## 星数曲线

```mermaid
xychart-beta
    title "nikolas-sapa/tokens-to-dollars 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bb3c941e089c` · [字段定义](../../DATASET.md)*
