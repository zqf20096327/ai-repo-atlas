# deployhq/review-council

⭐ 13 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/deployhq/review-council) · [官网](https://www.deployhq.com/free-tools/review-council) · 组织维护

**多模型交叉复核的 AI 代码审查插件**

一个运行于 Claude Code 会话内的多智能体代码审查插件：多个模型评审员独立审查 PR、代码或计划，经跨家族反驳（UPHELD/REFUTED/INCONCLUSIVE）与裁判去重、定级后输出按严重度排序的审查报告；通过人工确认的捕获门学习误报抑制与约定写入 learnings.md。默认仅打印报告，不自动推送提交或评论 PR；也可在 GitHub Actions 中无人值守运行。安装形式为 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型并行评审 + 跨家族反驳验证与裁判去重定级
- 发现按 [cross-reviewed]/[unverified] 徽章标注置信度
- 捕获门将人工分诊决策固化为误报抑制与约定并跨次召回
- 可选手动确认后将报告发布为 PR review，支持 GitHub Actions 运行

## 适用场景

- 在推送前用多个模型交叉审查本地改动
- 在 GitHub Actions 中对 PR 自动生成审查摘要
- 按团队误报经验持续抑制重复噪音发现

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Multi-agent code review for Claude Code. Multiple AI models review your PR, code, or plan independently; a cross-fam
> L14: The result: fewer false positives, broader coverage, and a clear priority order. Review Council is orchestrated loc

## 星数曲线

```mermaid
xychart-beta
    title "deployhq/review-council 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-23", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-17 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `adc12a164fbc` · [字段定义](../../DATASET.md)*
