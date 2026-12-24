# MichaelSyvovol/gamedev-career-agent

⭐ 4 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MichaelSyvovol/gamedev-career-agent) · 个人维护

**游戏行业求职的 Claude Code 插件：抓取评分岗位、看板跟踪、人工审批外发**

Career Hunter 是一个开源 Claude Code 插件，面向游戏行业求职者：从看板、ATS、Telegram、Gmail 等多来源发现职位并去重评分排序，在私有 kanban 看板展示，做公司合法性与薪资调研，并仅基于本人 CV 事实生成定制简历、求职信与招聘者邮件（附逐句原文引用）。核心机制是 PreToolUse 审批钩子拦截一切外发动作，绝不自动发送或投递。运行时仅依赖 Python 标准库，含 12 个 skills、8 个 agents、定时例程与每日摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PreToolUse 审批钩子拦截所有外发动作，人不批准不发送
- 多来源职位发现与评分摘要（去重、过滤、排序）
- 基于 CV 事实生成定制简历/求职信/邮件，每句附原文出处引用
- 三个定时 headless 例程（morning/gmail/nightly）+ 每日 Telegram 摘要

## 适用场景

- 自动化追踪游戏行业的职位发布并按评分排序
- 从自己的 CV 事实生成定制求职材料并人工确认后再发送
- 通过看板跟踪投递后的回复、面试与拒绝状态

## 场景标签

 · 领域:求职/职业工具

## 证据(README 行号)

> L7: An open-source Claude Code plugin that hunts game-industry jobs for you: it finds and scores postings, researches th
> L18: - Python standard library only at run time; counts of tests and components are under Inventory.

## 星数曲线

```mermaid
xychart-beta
    title "MichaelSyvovol/gamedev-career-agent 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `5db0cae982b5` · [字段定义](../../DATASET.md)*
