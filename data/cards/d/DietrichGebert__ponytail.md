# DietrichGebert/ponytail

⭐ 219,248 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/DietrichGebert/ponytail) · [官网](https://ponytail.dev) · 个人维护 · 中文 README

**让 AI 编码代理按极简原则写代码的提示词/技能包**

以单个 SKILL.md 提示词为核心的开发代理技能包，为 Claude Code、Codex 等提供『写最少必要代码』的阶梯式决策规则（复用现有代码→标准库→平台能力→最小实现），同时不削减验证、错误处理、安全与无障碍。附带 /ponytail-review（diff 审查）、/ponytail-audit（全仓库排序审计）、/ponytail-task-to-pr（任务到 PR 的多轮评审循环）等命令，以及 Claude Code 内展示成本/token/复用率的 band 与本地 dashboard。通过 plugin marketplace 或复制 AGENTS.md 安装。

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

- 七级代码复用阶梯：优先复用代码库、标准库与平台能力，最后才写新代码
- /ponytail-task-to-pr：worktree 分支开发，最多 10 轮无历史评审循环，不自动合并
- /ponytail-review 与 /ponytail-audit：读变更触及的代码而非仅 diff，覆盖 bug、安全、负载与测试
- Claude Code band 与本地 board：展示成本、token、agent 时间与代码复用率

## 适用场景

- 让 Claude Code/Codex 在写功能前先复用仓库已有组件
- 对当前 diff 或整个仓库做面向安全与测试缺口的代码审查
- 把工单/需求文本自动走完开发、测试与 PR 评审流程

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L116: Ponytail is one prompt: `skills/ponytail/SKILL.md`. The compact version, for agents that read a rules file, is `AG
> L120: **Claude Code**, as two separate prompts:

## 星数曲线

```mermaid
xychart-beta
    title "DietrichGebert/ponytail 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 196625 --> 221304
    line [198681, 199332, 200077, 200733, 201380, 202369, 203325, 204128, 204831, 205371, 205894, 206703, 207986, 208672, 209648, 210829, 212264, 213486, 214127, 215286, 215937, 216476, 217082, 217751, 218258, 218781, 219248]
```

2026-11-26 198,681 → 2026-12-25 219,248（+20,567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6fdc3aed133a` · [字段定义](../../DATASET.md)*
