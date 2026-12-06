# Bigdata-com/bigdata-cookbook

⭐ 39 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Bigdata-com/bigdata-cookbook) · [官网](http://www.bigdata.com) · 组织维护

**基于 Bigdata API 的金融文本分析示例笔记本库**

该仓库是一组可直接运行的 Jupyter 笔记本与工作流集合，调用 Bigdata.com API 与 Bigdata-Research-Tools 库，将非结构化的财经新闻、公告与电话会议记录转化为主题筛选、风险监测、情绪分析、叙事挖掘与报告生成结果。每个笔记本自包含，附带安装指南，多数提供可在 GitHub 浏览的静态 HTML 预览。面向研究团队、投资组合经理与策略分析师。使用需 Bigdata API 访问权限，笔记本按主题组织为约 20 个独立项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖股票、主权、加密、信贷、宏观等主题的约 20 个笔记本项目
- 多数项目提供 GitHub 上可浏览的静态 HTML 结果预览
- 基于 RAG 与 LLM 的情绪评分、叙事挖掘与报告生成
- 支持 Docker 或本地安装，笔记本自包含

## 适用场景

- 对公司池做主题敞口筛选与打分排名
- 监测信贷评级事件与信用风险叙事
- 批量生成组合内公司的分析师简报
- 跟踪央行与原油市场的每日话题摘要

## 场景标签

`RAG` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3: Turn unstructured financial news, filings, and transcripts into investment-ready intelligence. This repository is a 
> L104: - Grounded Q&A over the tearsheet via traditional RAG (OpenAI chat completions)
> L110: - LLM-based tone scoring with quarter-over-quarter comparability

## 星数曲线

```mermaid
xychart-beta
    title "Bigdata-com/bigdata-cookbook 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-06 38 → 2026-12-06 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `43cc5b796aa3` · [字段定义](../../DATASET.md)*
