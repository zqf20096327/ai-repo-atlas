# Wenaixi/dsh-superpower

⭐ 37 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wenaixi/dsh-superpower) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-superpower) · 个人维护 · 中文 README

**DSH 插件：移植 15 个工程纪律技能，双语描述与逐技能开关**

obra/superpowers 的 DSH 移植版，将 15 个工程方法论技能注入 ctx.skills，覆盖头脑风暴、计划编写、测试驱动开发、系统化调试、代码评审请求等环节。技能主体为上游英文原文（DSH 适配），每个 SKILL.md 同时声明中英双语 description，面板可在两者间切换；另提供逐技能开关，关闭后模型目录与斜杠命令均不可见。以 dsh.bundle 形式安装，状态写入 profile 的 cordis.patch.yml。Windows 下部分技能的辅助脚本需要 POSIX shell（bash）。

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

- 15 个上游 obra/superpowers 工程技能移植为 DSH 插件
- 每个技能的中英双语描述切换（中文/English/跟随宿主）
- 逐技能开关与批量启停，状态随 profile 持久化
- 同层同名冲突按 rank 10 注册，优先级低于项目与官方技能

## 适用场景

- 在 DSH 会话中按方法论流程驱动开发（设计→计划→子代理执行）
- 中文使用者切换技能描述语言辅助模型理解
- 按需关闭个别技能控制模型可见的技能目录

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A DSH port of obra/superpowers. 15 skills are injected into `ctx.skills`. Skill bodies are the upstream English ori
> L17: Requires the dsh runtime in the range `>=0.3.0-0 <=0.3.99` (`0.3.99` is a deliberate upper-bound sentinel that keep

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-superpower 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 29 --> 38
    line [30, 31, 33, 34, 35, 36, 37, 37]
```

2026-11-26 30 → 2026-12-25 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9687119c2d01` · [字段定义](../../DATASET.md)*
