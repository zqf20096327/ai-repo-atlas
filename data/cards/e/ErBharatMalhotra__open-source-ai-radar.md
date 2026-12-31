# ErBharatMalhotra/open-source-ai-radar

⭐ 23 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ErBharatMalhotra/open-source-ai-radar) · [官网](https://radar.bharatdn.com) · 个人维护

**追踪并评分 11,800+ 开源 AI 仓库的趋势监测平台**

以 GitHub API 为数据源的自动化平台：通过四层发现机制（topics、关键词、trending、自由文本搜索）收录仓库，按 Impact(40%)/Velocity(35%)/Health(25%) 三轴打分，支持异常与爆发检测、趋势解释和每周报告。数据存 SQLite，导出 JSON/CSV/RSS，用 Astro 构建静态站点部署到 GitHub Pages，并提供 JSON API 与 SVG 徽章。默认用规则分类（AI_PROVIDER=rule），可选 GitHub Models/OpenAI/Ollama 做分类；工作流经 GitHub Actions 每日多次自动运行，依赖 GitHub token 的速率限额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三轴评分体系（Impact/Velocity/Health）带历史快照追踪
- 基于星标的四层分层调度，适配 GitHub API 速率限额
- 异常检测、爆发检测与 why-trending 指标解释
- 静态网站（9,000+ 项目页）+ JSON API + RSS + SVG 徽章

## 适用场景

- 每周了解新兴开源 AI 项目的增长动态
- 为项目 README 挂实时评分徽章
- 通过 JSON API 或 CSV 做程序化数据分析
- 订阅 RSS 跟踪 trending 项目发现

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open Source AI Radar is a **continuously updated intelligence platform** that discovers, analyzes, scores, and track
> L18: - **Three-Axis Scoring** — Impact (40%) + Velocity (35%) + Health (25%) with historical tracking
> L229: AI_PROVIDER=rule      # Rule-based only (default, free)

## 星数曲线

```mermaid
xychart-beta
    title "ErBharatMalhotra/open-source-ai-radar 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-31"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-02 20 → 2026-12-31 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `425ca750e0e5` · [字段定义](../../DATASET.md)*
