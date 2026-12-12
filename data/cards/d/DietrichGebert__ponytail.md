# DietrichGebert/ponytail

⭐ 208,672 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DietrichGebert/ponytail) · [官网](https://ponytail.dev) · 个人维护 · 中文 README

**让 AI 编码代理按极简原则写代码的提示词技能包**

Ponytail 是一个以单一提示词（SKILL.md/AGENTS.md）为核心的 AI 编码代理技能包：在代理写代码前按七级阶梯（复用现有代码→标准库→平台特性→依赖→一行→最小实现）选择实现路径，并保证校验、错误处理、安全与可访问性不被削减。提供 /ponytail-review 差异评审、/ponytail-audit 全库审计、/ponytail-debt 技术债收集等命令；在 Claude Code 中附带成本/token/复用率状态栏与本地看板。安装方式为 Claude Code/Codex 插件市场，或复制规则文件到任意代理。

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

- 七级复用阶梯决定写码路径，逻辑代码附带小测试
- /ponytail-review 读取变更触及的代码而非仅 diff，覆盖 bug/安全/负载/测试
- Claude Code 专属状态栏显示成本、token、agent 时间与复用率
- 单一提示词文件（SKILL.md）可在多种代理间移植

## 适用场景

- 让 Claude Code/Codex 等编码代理少写冗余代码、降低 token 成本
- 对当前 diff 或整个仓库做侧重安全与测试的代码评审
- 收集代理留下的 shortcut 注释形成技术债台账

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L108: Ponytail is one prompt: `skills/ponytail/SKILL.md`. The compact version, for agents that read a rules file, is `AG
> L151: Commands need a skill-capable host (Claude Code, Codex, Devin CLI, OpenCode, Gemini, Antigravity CLI, pi, Hermes A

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `58d507f10d47` · [字段定义](../../DATASET.md)*
