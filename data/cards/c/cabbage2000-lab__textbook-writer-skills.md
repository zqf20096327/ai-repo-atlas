# cabbage2000-lab/textbook-writer-skills

⭐ 60 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/cabbage2000-lab/textbook-writer-skills) · [官网](https://github.com/cabbage2000-lab/textbook-writer-skills#readme) · 个人维护 · 中文 README

**装进 Claude Code/Codex 的 UbD 教材写作 skill 流水线**

一套由 5 个 skill 组成的教材写作流水线（v0.8.0）：先经教学定位、UbD 五件套、章节树三个阶段并以双 gate 停下等作者确认，再按四段式逐章写作并审核定稿。学科差异收拢为可插拔档案（stem/humanities/economics），理科逐题换路径复算、文科逐字核对引文出处，验证不了的标注「需作者确认」。每章独立写作、进度落盘 .progress.json 支持断点续写；安装方式包括复制提示词、插件市场一键安装与 SkillHub 国内源 CLI。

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

- UbD 逆向设计 + 双 gate 作者确认机制，倒推章节树与习题计划
- 每题按学科档案验证：理科换路径真算复核、文科逐字核对引文出处
- 每章独立写作、.progress.json 断点续写，不读其他章正文
- Bloom 认知层级标注与全书梯度体检自动告警

## 适用场景

- 把课程讲义整理成体系化的入门教材
- 为某学科写带例题验证记录的技术讲义
- 修订已有教材的指定章节并重新核验答案
- 仅从素材单独出一批带出处标注的练习题

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: Textbook-Writer-Skills 是一套装进编程智能体（Claude Code / Codex / 国内 WorkBuddy）的教材写作 skill 组合。它把成熟的教学设计方法装进 AI 的工作流：先想清楚「学生学完
> L71: **解法是先设计、后动笔。** 借用教育学的成熟方法「UbD 逆向设计」：动笔前先逼作者回答「学生学完该带走什么」，形成五件套——大概念、持久理解、核心问题、迁移目标、学习目标——作者确认后，才由此倒推章节树和每章的例题/习题计划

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `555c95a1ddb0` · [字段定义](../../DATASET.md)*
