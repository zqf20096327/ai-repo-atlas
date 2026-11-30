# bartczernicki/MachineLearning-BaseballPrediction-BlazorApp

⭐ 56 · C# · MIT · 推送 2026-11-23 · [GitHub](https://github.com/bartczernicki/MachineLearning-BaseballPrediction-BlazorApp) · [官网](https://baseballaiworkbench-dybyfmbvg8hdctds.b02.azurefd.net/) · 个人维护

**面向棒球名人堂预测分析探索的分布式 Web 应用**

以棒球名人堂入选分析为例展示 Decision Intelligence 的分布式 Blazor Web 应用：内置四个递进场景——规则判定（生涯 HR≥500）、单个 ML.NET 模型概率估计、双阶段多模型概率、以及三个 AI 代理（统计学家、机器学习专家、百科全书）加 Agent Q 综合的多代理检索。数据涵盖至 2025 赛季的历史打击数据，应用代码负责计算与敏感度区间，代理文案生成失败时结果仍可显示。支持 Docker 本地运行与 Azure 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个递进场景：规则、单模型概率、双阶段概率、多代理检索
- 三个独立代理加 Agent Q 定量综合，代理间不互看答案
- 内存中 ML.NET 模型快速预测，假想生涯长度滑块对比
- Docker 本地运行与 Azure Container Apps 部署集成

## 适用场景

- 通过棒球名人堂案例理解决策阈值与概率评估
- 查看多代理检索如何从不同证据来源独立分析
- 探索改变假设（生涯长度）如何影响预测结论

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L3: Baseball AI Workbench is a distributed web application for exploring Decision Intelligence through baseball Hall of 
> L32: ### 4. Multi-Agent Retrieval
> L81: - **Model Hosting:** Microsoft AI Foundry and Azure OpenAI.

## 星数曲线

```mermaid
xychart-beta
    title "bartczernicki/MachineLearning-BaseballPrediction-BlazorApp 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 56, 56]
```

2026-10-28 55 → 2026-11-30 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9904dc2d7a4c` · [字段定义](../../DATASET.md)*
