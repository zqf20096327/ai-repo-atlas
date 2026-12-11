# Wenaixi/dsh-superpower

⭐ 34 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Wenaixi/dsh-superpower) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-superpower) · 个人维护 · 中文 README

**DeepSeek Harness 的 15 个工程纪律技能插件，双语描述**

obra/superpowers 的 DSH 移植版：将 15 个工程方法论技能注入 ctx.skills，覆盖头脑风暴、计划编写、测试驱动开发、系统化调试、代码审查请求等环节。技能正文保持英文原文，面板可将每个技能在模型目录与斜杠命令菜单中显示的描述在中英文间切换，且每个技能可独立开关。以 dsh.bundle 形式分发，需先安装 dsh 运行时，状态存于 profile 的 cordis.patch.yml。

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

- 15 个技能注入 ctx.skills，含 TDD、调试、代码审查等工程纪律方法
- 每个技能可独立开关，关闭后模型与斜杠命令两侧同时不可见
- 描述支持中文/英文/跟随宿主三态切换，技能正文保持英文原文
- 同层同名冲突时以 rank 10 优先，可通过 HMR 重建

## 适用场景

- 为 DeepSeek Harness 会话添加设计先行、测试驱动的工程流程
- 团队中英文成员共用同一套技能但以各自语言查看描述
- 按需禁用部分技能，控制模型可见的技能目录

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: A DSH port of obra/superpowers. 15 skills are injected into `ctx.skills`. Skill bodies are the official English ori
> L17: Requires the dsh runtime (`npm i -g @deepseek-ai/dsh`); Node and pnpm floors are in the badges above.

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-superpower 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-11"]
    y-axis "stars" 28 --> 35
    line [29, 30, 29, 30, 31, 33, 34, 34]
```

2026-11-12 29 → 2026-12-11 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `28f7f99a3e41` · [字段定义](../../DATASET.md)*
