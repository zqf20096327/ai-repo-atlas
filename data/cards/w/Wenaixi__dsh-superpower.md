# Wenaixi/dsh-superpower

⭐ 36 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Wenaixi/dsh-superpower) · [官网](https://www.npmjs.com/package/@wenaixi/dsh-superpower) · 个人维护 · 中文 README

**为 dsh 用户注入 15 个 obra/superpowers 工程纪律技能的插件**

obra/superpowers 的 DSH 移植：以 dsh.bundle 形式将 15 个工程方法论技能注入 ctx.skills，涵盖头脑风暴、计划编写、测试驱动开发、系统化调试、代码审查与子代理派发等；技能正文保留上游英文原文，每个 SKILL.md 附中英双语描述，插件面板支持切换模型看到的描述语言并逐技能开关，开关状态存于 profile 的 cordis.patch.yml。安装前需全局安装 dsh 运行时（npm 包），Node 与 pnpm 有版本下限；亦支持源码构建后本地路径安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个工程方法论技能（brainstorming/TDD/systematic-debugging/code-review 等）
- 技能描述中英双语自由切换，仅改模型可见描述、不改技能正文
- 逐技能开关 + 批量启停/恢复默认/搜索，状态随 profile 存储
- 同层同名技能按 rank 仲裁，本包注册 rank 10 且优先生效

## 适用场景

- 在 dsh 中以'设计先行、计划切分、测试驱动'流程驱动编码会话
- 为中文用户切换模型可见的技能描述语言
- 在插件面板按需启停单个工程技能

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A DSH port of obra/superpowers. 15 skills are injected into `ctx.skills`. Skill bodies are the official English ori
> L17: Requires the dsh runtime (`npm i -g @deepseek-ai/dsh`); Node and pnpm floors are in the badges above.

## 星数曲线

```mermaid
xychart-beta
    title "Wenaixi/dsh-superpower 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 29 --> 37
    line [30, 31, 33, 34, 35, 36, 36]
```

2026-11-22 30 → 2026-12-21 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f54b663d0f25` · [字段定义](../../DATASET.md)*
