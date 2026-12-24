# berserkross/socratic-midwife-skill

⭐ 3 · MIT · 推送 2026-12-03 · [GitHub](https://github.com/berserkross/socratic-midwife-skill) · 个人维护 · 中文 README

**给 Claude Code/Codex 等用的苏格拉底式追问技能包**

一个面向 agent 技能框架的提问式技能（SKILL.md 为单一来源），提供两种模式：对话模式复述立场后每次只提一个问题并等待；结构化模式一次性输出五段内容（复述→三大挑战→未见图景→意料外的问题→更锐利的问题）。通过 disable-model-invocation 与 allow_implicit_invocation 配置禁止隐式触发，仅在用户显式调用时生效。支持 Claude Code、Codex、DSH、DeepTutor 四种载体，对话主动追问上限 7 轮，MIT 许可，SemVer 版本管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式：对话式单问等待与五段结构化一次性输出
- 反谄媚设计：不赞美、不无理由附和、不代答
- 显式调用机制，禁止模型自行隐式触发
- 提供各 harness 的安装路径、验证与回滚说明

## 适用场景

- 写作/决策前让 AI 逼问我的论点薄弱处
- 避免 AI 助手一味附和自己的观点
- 需要一次性得到结构化批评清单时用结构化模式

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A dual-mode Socratic questioning skill (the "midwife" method) for Claude Code, Codex and DSH. **It never runs unless
> L15:   SKILL.md              # the skill itself (single source of truth)

## 星数曲线

```mermaid
xychart-beta
    title "berserkross/socratic-midwife-skill 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9fe1d0444305` · [字段定义](../../DATASET.md)*
