# darren7753/Vidio-Google-Play-Reviews

⭐ 12 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/darren7753/Vidio-Google-Play-Reviews) · [官网](https://vidioreviews.streamlit.app/) · 个人维护

**印尼 Vidio 应用 28.4 万条 Google Play 评论数据集与流水线**

对印尼流媒体应用 Vidio 的 Google Play 评论进行每日抓取，自 2015 年 5 月起累计 284,000 条；2023 年起的评论由开源印尼语模型 Sahabat-AI 9B 在免费 GPU（Kaggle）上打标签。数据以 Parquet 文件存储并用 DuckDB 查询，通过 GitHub Actions 定时运行，配 Streamlit 实时仪表盘展示日/周/月/季/年的负面占比与投诉主题分布。作者曾在 Vidio 实习；流水线规则为自动运行、零成本、不依赖付费 API。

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

- 284,000 条评论自 2015 年起每日抓取，2023 年起经 Sahabat-AI 9B 打标
- Parquet + DuckDB 存储查询，GitHub Actions 定时运行，无付费 API
- Streamlit 仪表盘输出日/周/月/季/年评论摘要
- 识别并重新打标被编辑过的评论

## 适用场景

- 分析印尼应用商店用户投诉主题的时间趋势
- 复用该 ETL 流水线抓取其他 Google Play 应用的评论
- 研究开源小模型（Sahabat-AI）在印尼语文本标注上的用法

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **What 284,000 Google Play Store reviews, written since May 2015, say about Indonesia's Vidio app: scraped every day
> L28: |**Who reads the reviews**|GPT-3.5 Turbo, paid per token|Sahabat-AI 9B, an open Indonesian model on a free GPU|

## 星数曲线

```mermaid
xychart-beta
    title "darren7753/Vidio-Google-Play-Reviews 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-26 12 → 2026-12-27 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3770694e5a5a` · [字段定义](../../DATASET.md)*
