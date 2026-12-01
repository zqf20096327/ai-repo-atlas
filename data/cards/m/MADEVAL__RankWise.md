# MADEVAL/RankWise

⭐ 49 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/MADEVAL/RankWise) · [官网](https://www.skills.sh/madeval/rankwise) · 个人维护

**面向内容创作者的 LLM 提示词系统：生成与审计 SEO 内容**

RankWise 是一份可加载到任意 LLM 的 SKILL.md 提示词系统，将模型转变为 SEO 内容工程师，提供生成、改写、审计、元标签、内容简报、快速修复六种模式，内容按 49 个 SEO 排名因子、5 类加权规则打分。附带 Python 校验器可确定性计算 16 项因子（词数、可读性、关键词密度等），支持 9 种语言的分语言参数。运行仅需带系统提示词字段的 LLM，无需 API key；完整技能功能需支持从文件夹加载技能的系统（OpenCode、Claude Code）。范围限于内容层面，不覆盖页面速度、Core Web Vitals 等技术指标。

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

- 六种模式：生成/改写/审计/元标签/简报/快速修复
- 49 因子加权评分卡（CRITICAL=×3 等 4 级权重）
- Python 校验器确定性计算 16/49 因子，支持 9 种语言
- 与 human-ai、MindFluence 技能定义了组合流水线

## 适用场景

- 按关键词生成 SEO 优化的文章与元标签
- 对已有内容逐项打分并给出优先级修复清单
- 从 URL 抓取旧文并做 SEO 改写
- 为落地页生成完整的内容简报与编辑计划

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L12: An AI skill system that generates, rewrites, and audits content against 49 SEO ranking factors - covering everythin
> L32: 1. **Load `SKILL.md`** as a system prompt into any LLM.

## 星数曲线

```mermaid
xychart-beta
    title "MADEVAL/RankWise 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-22", "2026-12-01"]
    y-axis "stars" 29 --> 50
    line [30, 33, 30, 37, 40, 42, 47, 48, 49, 49]
```

2026-10-29 30 → 2026-12-01 49（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a3047e95e862` · [字段定义](../../DATASET.md)*
