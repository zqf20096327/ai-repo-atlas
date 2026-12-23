# AgriciDaniel/claude-seo

⭐ 36,592 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AgriciDaniel/claude-seo) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**SEO 从业者在 Claude Code 内运行全站 SEO 审计的插件**

Claude Code 插件，输入任一网址后以并行 agent 执行 10-15 分钟的 SEO 审计：覆盖技术 SEO（抓取、索引、站点地图、Core Web Vitals）、E-E-A-T 内容质量、Schema.org 结构化数据、AI 搜索引用（GEO）、本地与电商 SEO。由 30 个子技能与 20 个专项 agent 组成，最多 18 个 agent 并行工作，输出按优先级排序的行动计划，报告存为 Markdown/PDF/HTML/Excel。需 Claude Code 1.0.33+，Codex 有降级支持（子 agent 与守卫 hook 不运行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 13.4 天,年发版 29,28 位贡献者
- 涨星:近 1 天 **+84**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,937(29 个 release)
- 平台:MACOS / LINUX · 协议:MCP

## 能力要点

- 30 个子技能 + 20 个专项 agent，最多 18 个并行审计
- 覆盖 AI 搜索引用评估（GEO/AEO）与 agent 就绪检查（llms.txt、WebMCP）
- 报告输出 Markdown、PDF、HTML 与 Excel
- 本地运行，/seo setup 自建隔离 Python 环境与无头浏览器

## 适用场景

- SEO 机构为客户批量做每周审计
- 企业内部团队在评审前做二次检查含 AI 搜索
- 自由顾问在初次通话中现场出审计分数

## 场景标签

 · 领域:营销/SEO 工具

## 证据(README 行号)

> L26: **Claude SEO is a free SEO plugin for Claude Code.** Give it any website and it runs a full SEO audit in 10 to 15 m
> L36: Claude SEO is built from 30 sub-skills and 20 specialist agents, and up to 18 agents work on your site at the same 
> L163: You need Claude Code 1.0.33 or newer. Run these three commands inside it:

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-seo 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 31107 --> 37090
    line [31605, 31934, 32404, 32627, 32856, 33050, 33287, 33666, 34098, 34421, 34689, 34797, 34933, 35086, 35303, 35411, 35515, 35632, 35735, 35886, 35978, 36116, 36222, 36295, 36386, 36496, 36592]
```

2026-11-24 31,605 → 2026-12-23 36,592（+4,987）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2d94a5f9f4bf` · [字段定义](../../DATASET.md)*
