# AgriciDaniel/claude-blog

⭐ 3,032 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AgriciDaniel/claude-blog) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**Claude Code 博客写作插件：调研、成文、评分、门禁后交付**

以 Claude Code 插件形式分发的博客写作工具集：输入主题后由研究 agent 检索分级来源，写作 agent 生成 answer-first 文章，SEO agent 检查页面元素，独立 reviewer 按 100 分制评分并阻止低于 90 分或含 P0 问题的稿件，另有五道交付门禁。输出 Markdown、HTML、PDF 与带许可信息的配图。由 32 个 skills、5 个 agents 和 30 个 /blog 子命令组成，依赖 Claude Code 与 Python 3.11.5+。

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

- 5 个专职 agent（研究/写作/SEO/评审/翻译），agent 均不能直接写文件，由 /blog 校验路径后保存
- blog-reviewer 100 分制评分，低于 90 或 P0 问题阻止交付，五道交付门禁
- /blog factcheck 抓取每条引用来源核实论断
- 多语言写作与 hreflang 本地化，支持识别 Next.js/Astro/Hugo 等 10 种平台

## 适用场景

- 为一篇文章完成从选题调研、写作到评分交付的全流程
- 内容团队按统一标准对文章打分与事实核查
- 多语言市场的一次性写作、翻译与本地化
- 检查已有文章被 AI 搜索引用的就绪度

## 场景标签

`AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Claude Blog is a free blog writing skill for Claude Code.** Give it a topic and it researches current sources, wr
> L34: Claude Blog is built from 32 skills and 5 specialist agents, with 30 `/blog` commands for everything around the pos

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-blog 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2644 --> 3040
    line [2677, 2702, 2719, 2731, 2747, 2751, 2758, 2768, 2783, 2810, 2823, 2826, 2835, 2836, 2843, 2861, 2865, 2872, 2876, 2904, 2933, 2950, 2965, 2982, 2997, 3007, 3007]
```

2026-11-08 2,677 → 2026-12-08 3,007（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `9040adb441b1` · [字段定义](../../DATASET.md)*
