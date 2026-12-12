# DietrichGebert/ponytail

⭐ 209,648 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/DietrichGebert/ponytail) · [官网](https://ponytail.dev) · 个人维护 · 中文 README

**让 AI 编码代理按最小实现原则写代码的提示词/技能包**

以单个提示词（skills/ponytail/SKILL.md 与 AGENTS.md 规则文件）为核心的行为约束包，装入 Claude Code、Codex 等代理后，代理写代码前按七级阶梯判定（已有实现→标准库→平台特性→最小实现），并附带 /ponytail-review 代码审查、/ponytail-audit 全仓审计、/ponytail-debt 捷径登记、成本/token 统计面板（band/board）等命令。README 基于其基准数据声称减少代码量、成本与 token，要求带技能的主机才能使用命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 29,128 位贡献者
- 涨星:近 1 天 **+1,217**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 七级实现阶梯提示词：优先复用已有代码、标准库与平台特性
- /ponytail-review 读取变更触及的全部代码，检查 bug/安全/测试缺失
- /ponytail-audit 全仓审计并按优先级排序修复项
- Claude Code 内成本/token/复用率统计 band 与本地 board 页面

## 适用场景

- 约束 AI 编码代理少写不必要的代码
- 对当前 diff 或整个仓库做安全与测试审查
- 统计各项目的代理耗时、成本与 token 消耗

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L108: Ponytail is one prompt: `skills/ponytail/SKILL.md`. The compact version, for agents that read a rules file, is `AG
> L152: Commands need a skill-capable host (Claude Code, Codex, Devin CLI, OpenCode, Gemini, Antigravity CLI, pi, Hermes A

## 星数曲线

```mermaid
xychart-beta
    title "DietrichGebert/ponytail 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 188474 --> 210508
    line [190310, 190787, 191344, 192140, 192965, 193971, 194791, 195533, 196267, 196817, 197524, 198681, 199332, 200077, 200733, 201380, 202369, 203325, 204128, 204831, 205371, 205894, 206703, 207986, 208672]
```

2026-11-13 190,310 → 2026-12-12 208,672（+18,362）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1502fc384e3a` · [字段定义](../../DATASET.md)*
