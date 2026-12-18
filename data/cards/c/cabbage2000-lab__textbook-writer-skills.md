# cabbage2000-lab/textbook-writer-skills

⭐ 60 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/cabbage2000-lab/textbook-writer-skills) · [官网](https://github.com/cabbage2000-lab/textbook-writer-skills#readme) · 个人维护 · 中文 README

**给教师/创作者的 Claude Code 教材写作 skill 套件**

装进编程智能体宿主的 6 个教材写作 skill：按 UbD 逆向设计先产出教学定位与五件套，经两处作者确认 gate 后倒推章节树，再按四段式逐章写作并审核定稿为 Word。学科差异收拢为 stem/humanities/economics 三份可插拔学科档案，分别采用真算复核、逐字核对引文出处或混合验证；验证不了的结论标注「需作者确认」。进度落盘 .progress.json，中断可续写。支持 Claude Code、Codex、WorkBuddy 三个宿主，提供插件市场与 SkillHub 国内安装源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UbD 五件套与章节树两处 gate 由作者明确确认后才继续
- 三份学科档案定义验证手段：理科复算、文科逐字核对引文、经济学混合
- 逐章独立写作 + .progress.json 断点续写，控制上下文占用
- 全书 Bloom 认知层级梯度体检与跨章术语/先修衔接核查

## 适用场景

- 把一门学科写成有主线和梯度检验的成体系教材
- 依据已有讲义、错题和笔记逐章写作或修订教材
- 教师按教材章节或单份素材备课、生成课时教案
- 对现有教材稿件做只读审校并逐题核验答案

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: Textbook-Writer-Skills 是一套装进编程智能体（Claude Code / Codex / 国内 WorkBuddy）的教材写作 skill 组合。它把成熟的教学设计方法装进 AI 的工作流：先想清楚「学生学完
> L71: **解法是先设计、后动笔。** 借用教育学的成熟方法「UbD 逆向设计」：动笔前先逼作者回答「学生学完该带走什么」，形成五件套——大概念、持久理解、核心问题、迁移目标、学习目标——作者确认后，才由此倒推章节树和每章的例题/习题计划
> L126: 三个宿主都能用：Claude Code、Codex、WorkBuddy。

## 星数曲线

```mermaid
xychart-beta
    title "cabbage2000-lab/textbook-writer-skills 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 47 --> 61
    line [48, 49, 50, 53, 54, 55, 57, 58, 59, 60]
```

2026-11-19 48 → 2026-12-18 60（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a309155df476` · [字段定义](../../DATASET.md)*
