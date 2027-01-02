# AgriciDaniel/claude-blog

⭐ 3,279 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AgriciDaniel/claude-blog) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**Claude Code 博客写作技能集：调研、写作、评审后交付**

以 Claude Code 插件形式提供的博客写作技能集合，含 32 个 skills、5 个 agent、30 个 /blog 子命令。给定主题后经网页调研、分层来源标注、写作、SEO 检查、独立评审打分（低于 90 分或存在 P0 问题则阻断）及五道交付门控后输出 Markdown、HTML 与 PDF 成品。要求 Claude Code 与 Python 3.11.5+，可选渲染依赖通过 pip 安装。面向博主、内容/SEO 团队与多语言多客户的代理机构。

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

- 32 个 skills、5 个 agent、30 个 /blog 命令覆盖策略、写作、质检、多语言与媒体
- blog-reviewer 独立打分（满分 100），低于 90 或 P0 问题即阻断交付
- /blog factcheck 逐条抓取引用页面核验声明来源
- 自动检测 Next.js/Astro/Hugo/WordPress 等 11 种平台并匹配 frontmatter 与 schema

## 适用场景

- 一句话生成经过来源核验与评审的博客文章
- 为多个客户、多种语言统一管理和交付内容
- 对已有文章做 SEO 打分与事实核查
- 规划选题簇与编辑日历并做内容衰减分析

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L30: **Claude Blog is a free blog writing skill for Claude Code.** Give it a topic and it researches current sources, wr
> L40: Claude Blog is built from 32 skills and 5 specialist agents, with 30 `/blog` commands for everything around the pos
> L186: **Who it is for:**

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-blog 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2935 --> 3300
    line [2965, 2982, 2997, 3007, 3032, 3047, 3062, 3072, 3079, 3097, 3118, 3126, 3141, 3149, 3157, 3162, 3176, 3184, 3203, 3213, 3222, 3234, 3240, 3259, 3266, 3270, 3270]
```

2026-12-04 2,965 → 2027-01-02 3,270（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4f9255618be4` · [字段定义](../../DATASET.md)*
