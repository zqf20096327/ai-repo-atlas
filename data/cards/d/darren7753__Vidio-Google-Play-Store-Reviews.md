# darren7753/Vidio-Google-Play-Store-Reviews

⭐ 12 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/darren7753/Vidio-Google-Play-Store-Reviews) · [官网](https://vidioreviews.streamlit.app/) · 个人维护

**印尼 Vidio 应用 28.4 万条 Google Play 评论的数据集与日报表**

作者（曾在 Vidio 实习）每日抓取 Vidio 应用的 Google Play 商店评论，2015 年 5 月以来累计 284,000 条；2023 年起的评论由开源印尼语模型 Sahabat-AI 9B 标注（经 llama.cpp 在 Kaggle 免费 GPU 上运行）。存储用 Parquet 文件、以 DuckDB 查询，更新流程经 GitHub Actions 定时执行，分析结果展示在 Streamlit 仪表盘上。README 逐日/周/月/季列出负面比例、投诉主题（缓冲卡顿、广告、支付、登录等）及代表性评论原文。项目声明不依赖付费 API、失败时下次运行重试、可检测编辑过的评论并重新标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2015 年以来 284,000 条评论，每日抓取，2023 年起经 Sahabat-AI 标注
- Parquet 存储 + DuckDB 查询 + GitHub Actions 定时更新
- Streamlit 仪表盘展示日/周/月/季的负面比例与主题分布
- 自述不依赖付费 API，全流程零成本运行

## 适用场景

- 分析印尼语应用评论的情感与投诉主题分布
- 复用其 ETL 流程抓取并标注 Google Play 商店评论
- 查看 Vidio 应用用户长期满意度变化趋势

## 场景标签

 · 领域:数据分析/应用评论数据集

## 证据(README 行号)

> L3: **What 284,000 Google Play Store reviews, written since May 2015, say about Indonesia's Vidio app: scraped every day
> L28: |**Who reads the reviews**|GPT-3.5 Turbo, paid per token|Sahabat-AI 9B, an open Indonesian model on a free GPU|
> L30: |**Storage**|MongoDB Atlas, fully reloaded every run|Parquet files in this repo, queried with DuckDB|

## 星数曲线

```mermaid
xychart-beta
    title "darren7753/Vidio-Google-Play-Store-Reviews 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-30 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `19cba5e485f1` · [字段定义](../../DATASET.md)*
