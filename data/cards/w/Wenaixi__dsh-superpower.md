# Wenaixi/dsh-superpower

⭐ 37 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Wenaixi/dsh-superpower) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-superpower) · 个人维护 · 中文 README

**DSH 插件：15 个工程纪律技能，双语描述与逐项开关**

obra/superpowers 的 DSH 移植版：将 15 个工程方法论技能注入 DSH 的 ctx.skills，覆盖设计先行、计划拆分、测试驱动开发、系统化调试、完成前验证、代码评审等环节。技能正文为上游英文原文的 DSH 适配，每个 SKILL.md 同时声明英文与中文 description，面板可在两者间切换。每个技能提供独立开关，关闭后模型目录与斜杠命令均不可见。仅写入 profile 的 cordis.patch.yml 配置，支持卸载与 HMR 重建。依赖 dsh 运行时 0.4 版本线。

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

- 15 个技能注入 ctx.skills，正文为上游英文原文
- 每个 SKILL.md 声明英文与中文双语 description，面板可切换
- 逐技能开关：关闭后模型目录与 skill 工具调用均拒绝
- 状态存于 profile 的 cordis.patch.yml，随 profile 迁移

## 适用场景

- 在 DSH 会话中按方法论驱动开发：头脑风暴→写计划→子代理执行
- 调试时强制先找根因再修复，完成前运行验证命令
- 中文环境下让模型看到中文技能描述

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: A DSH port of obra/superpowers. 15 skills are injected into `ctx.skills`. Skill bodies are the upstream English ori
> L17: Requires the dsh runtime in the range `>=0.4.0-alpha.1 <=0.4.99` (`0.4.99` is a deliberate upper-bound sentinel tha
> L51: A prescriptive engineering methodology: design first, slice the plan into verifiable steps, drive with tests, find 

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-superpower 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-24", "2027-01-01"]
    y-axis "stars" 30 --> 38
    line [31, 33, 34, 35, 36, 37, 37]
```

2026-12-02 31 → 2027-01-01 37（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `54e854fa0879` · [字段定义](../../DATASET.md)*
