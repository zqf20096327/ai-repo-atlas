# darren7753/vidio_google_play_store_reviews

⭐ 12 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/darren7753/vidio_google_play_store_reviews) · [官网](https://vidioreviews.streamlit.app/) · 个人维护

**Vidio 应用 28.4 万条 Google Play 评论的自动抓取、LLM 标注与可视化数据管道**

每日通过 GitHub Actions 抓取印尼流媒体应用 Vidio 的 Google Play 评论，存为 Parquet 文件并用 DuckDB 查询；用开源印尼语模型 Sahabat-AI 9B（经 llama.cpp 在免费 GPU 上运行）为每条评论打情感与九类话题标签，标注方式是读取各话题字母的 next-token 概率而非生成文本；再用 Streamlit 仪表盘展示趋势、话题与模型生成的摘要。全流程无服务器、无付费 API，数据存于 Git 仓库可回溯；README 注明标注准确率尚未量化评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28.4 万条评论按月存 Parquet（约 17 MB），用 DuckDB 查询
- 基于 next-token 概率的话题标注，附带置信度，无需解析生成文本
- Sahabat-AI 9B 运行于免费 GPU（Kaggle），无付费 API 依赖
- AI 摘要经事实注入与逐行校验，未通过时回退为纯数据展示

## 适用场景

- 跟踪 Vidio 应用用户差评的话题演变
- 复用零成本抓取加本地 LLM 标注的数据管道模式
- 查看印尼语应用评论的情感与话题分析仪表盘

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **What 284,000 reviews say about Indonesia's Vidio app: scraped every day, read by an Indonesian language model, and
> L92: For every review since 2023, even a single "mantap", it picks:
> L161: **vidioreviews.streamlit.app**

## 星数曲线

```mermaid
xychart-beta
    title "darren7753/vidio_google_play_store_reviews 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-21 12 → 2026-12-24 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e9018feaad67` · [字段定义](../../DATASET.md)*
