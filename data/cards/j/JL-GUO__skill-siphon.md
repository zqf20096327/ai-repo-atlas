# JL-GUO/skill-siphon

⭐ 34 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/JL-GUO/skill-siphon) · 个人维护 · 中文 README

**给 Agent 用户的 skill 经验提炼器：把高星 skill 炼成学习资料**

本身是一个遵循 Agent Skills 协议（SKILL.md + references/）的技能包：给定学习领域或指定 skill，先搜索并列出 3–5 个候选供选择，再深读技能源文件，凝练步骤背后的做法、理由与取舍，生成学习指南、上手实践、来源与边界三份 Markdown 资料。明确不执行源 skill 的安装与外部操作指令，输出保留原署名与许可信息。可装在 Claude Code、Codex、Cursor 等兼容 runtime 中使用，也提供 skills.sh/npx 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按领域搜索并列 3–5 个候选 skill 供用户选定后深读
- 默认生成学习指南、上手实践、来源与边界三份 Markdown
- 基于开放 Agent Skills 协议，兼容多种 agent runtime
- 只读分析源 skill，不执行其安装与外部操作指令

## 适用场景

- 想入门新领域，让 agent 帮我筛选并提炼可学的 skill 经验
- 收藏了很多 skill 但读不懂门道，转成能练习的资料
- 把某个 skill 的经验改编成适合新手讲解的版本

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L23: **吸星大法**是一枚 Agent Skill：把优秀 skill 里可学习的工作经验吸纳进来，凝练成你**能理解、能练习、能用上**的学习资料——学会这项工作怎样做、为何这样做、怎样判断好坏，以及情况变化时如何调整。判断力，包含
> L105: 基于开放的 **Agent Skills** 协议（`SKILL.md` + `references/`），可在 WorkBuddy、Claude Code、Codex、Cursor、Gemini CLI、OpenCode、De

## 星数曲线

```mermaid
xychart-beta
    title "JL-GUO/skill-siphon 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-16", "2026-12-19"]
    y-axis "stars" 24 --> 35
    line [25, 27, 29, 30, 32, 33, 34, 34]
```

2026-11-20 25 → 2026-12-19 34（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4ae28411a3bd` · [字段定义](../../DATASET.md)*
