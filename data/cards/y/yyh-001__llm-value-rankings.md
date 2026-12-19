# yyh-001/llm-value-rankings

⭐ 34 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/yyh-001/llm-value-rankings) · [官网](https://yyh-001.github.io/llm-value-rankings/) · 个人维护 · 中文 README

**每日更新的 300+ 大模型性价比排行榜静态网站**

一个每日自动更新的 LLM 性价比排行榜：以 Artificial Analysis 智能指数、OpenRouter 输出速度与混合价格合成价值分（指数公式，log10 归一到 15–100 展示），并聚合 19+ 渠道的订阅与官方 API 价格，支持按最低渠道价重排、Pareto 图、日环比排名变化、中英双语与暗色模式。纯静态站点，无后端无数据库，GitHub Actions 每日抓取数据，可本地预览或一键部署到 GitHub Pages。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 价值分公式 2^((Intel-30)/4) × Speed^0.45 / Price，每日更新
- 聚合 19+ 渠道价格源（real-api-pricing、IteraCompute、OpenRouter）
- GitHub Actions 自动抓数，静态站点无后端、无构建步骤
- 排除规则：智能分低于 25、缺速度/价格数据、名称含 distill

## 适用场景

- 按每美元智力产出对比选择要调用的 LLM
- 查看各模型在不同渠道（订阅/官方 API/按量付费）的价格差异
- 追踪排行榜每日排名变化找出新上榜的高性价比模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Find the best value AI models — intelligence per dollar, ranked daily.**
> L17: LLM Value Rankings compares **300+ LLMs** by combining:
> L27: > Static site · zero backend · deploy with GitHub Pages in one minute.

## 星数曲线

```mermaid
xychart-beta
    title "yyh-001/llm-value-rankings 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 29 --> 35
    line [30, 31, 30, 31, 32, 33, 34, 34]
```

2026-11-20 30 → 2026-12-19 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `61361cb3458b` · [字段定义](../../DATASET.md)*
