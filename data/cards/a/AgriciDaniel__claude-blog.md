# AgriciDaniel/claude-blog

⭐ 3,213 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AgriciDaniel/claude-blog) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**给博主和内容团队的 Claude Code 博客写作插件**

以 Claude Code 插件形式安装的博客写作工具：给出话题后，由 researcher/writer/seo/reviewer/translator 五个子代理完成来源检索（tier 1-3 带日期）、answer-first 写作、SEO 检查、百分制评分（低于 90 或 P0 问题阻断交付）与翻译本地化。提供 32 个技能、30 个 /blog 子命令，覆盖策略、选题簇、审计、事实核查、配图与音频生成（Gemini，需确认费用）、多语言 hreflang。输出 Markdown、HTML、PDF 及多宽度截图。依赖 Claude Code 与 Python 3.11.5+；无渲染器时 gate 3 阻断交付而非跳过。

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

- 独立 reviewer 代理按 100 分制评分并阻断不达标稿件
- /blog factcheck 逐条抓取引用页核实声明
- 五个代理均不直接写文件，由主会话验证路径后保存
- 自动检测 Next.js/Astro/Hugo/Jekyll 等 11 种平台并适配 frontmatter 与 schema

## 适用场景

- 一句话生成经过来源核查和评分的博客文章
- 内容团队用统一评分与五道交付关卡把控稿件质量
- 多语言市场一次性写作、翻译并加 hreflang 标签
- 审计已有博客的关键词自相竞争与流量衰减

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L24: **Claude Blog is a free blog writing skill for Claude Code.** Give it a topic and it researches current sources, wr
> L34: Claude Blog is built from 32 skills and 5 specialist agents, with 30 `/blog` commands for everything around the pos

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-blog 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2826 --> 3248
    line [2861, 2865, 2872, 2876, 2904, 2933, 2950, 2965, 2982, 2997, 3007, 3032, 3047, 3062, 3072, 3079, 3097, 3118, 3126, 3141, 3149, 3157, 3162, 3176, 3184, 3203, 3213]
```

2026-11-26 2,861 → 2026-12-25 3,213（+352）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `19ffeea6f489` · [字段定义](../../DATASET.md)*
