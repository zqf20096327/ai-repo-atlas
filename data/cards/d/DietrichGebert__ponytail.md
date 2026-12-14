# DietrichGebert/ponytail

⭐ 212,264 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/DietrichGebert/ponytail) · [官网](https://ponytail.dev) · 个人维护

**给 AI 编码 agent 加载的极简主义编程风格提示词与技能**

Ponytail 是一个以单个提示词（SKILL.md / AGENTS.md）为核心的 AI 编码 agent 技能：在写代码前按七级阶梯判断（是否需要、复用现有代码、标准库、平台特性等），只写任务所需的最小代码，同时保留验证、错误处理、安全与无障碍检查。提供 /ponytail-review、/ponytail-audit、/ponytail-task-to-pr 等命令，可在 Claude Code 显示成本与 token 用量的状态栏。通过 Claude Code 或 Codex 的 plugin marketplace 安装，其他 agent 可复制规则文件。作者附基准测试数据；状态栏功能要求 Claude Code 2.1.290 以上。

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

- 七级代码决策阶梯：优先复用现有代码/标准库/平台特性
- 全仓库审计命令按优先级排序问题，覆盖 bug、安全与缺失测试
- 任务到 PR 流程：worktree 分支开发，10 轮独立评审循环，不自动合并
- 一个提示词适配多 agent（Claude Code、Codex、Cursor、Copilot 等约 20 种）

## 适用场景

- 减少 AI agent 生成代码的体量与 token 成本
- 对现有仓库做安全与 bug 的全库审计
- 把工单自动转成经过多轮评审的 GitHub PR

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L116: Ponytail is one prompt: `skills/ponytail/SKILL.md`. The compact version, for agents that read a rules file, is `AG
> L160: Commands need a skill-capable host (Claude Code, Codex, Devin CLI, OpenCode, Gemini, Antigravity CLI, pi, Hermes A

## 星数曲线

```mermaid
xychart-beta
    title "DietrichGebert/ponytail 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 189396 --> 212777
    line [191344, 192140, 192965, 193971, 194791, 195533, 196267, 196817, 197524, 198681, 199332, 200077, 200733, 201380, 202369, 203325, 204128, 204831, 205371, 205894, 206703, 207986, 208672, 209648, 210829]
```

2026-11-15 191,344 → 2026-12-14 210,829（+19,485）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d7b70de80298` · [字段定义](../../DATASET.md)*
