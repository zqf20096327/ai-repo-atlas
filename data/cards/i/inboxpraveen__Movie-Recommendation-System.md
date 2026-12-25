# inboxpraveen/Movie-Recommendation-System

⭐ 249 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/inboxpraveen/Movie-Recommendation-System) · [官网](https://inboxpraveen.github.io/projects/project-3.html) · 个人维护

**基于内容的电影推荐系统：训练管线加 Django 查询应用**

内容型电影推荐器，相似度来自影片的体裁、关键词、制片厂、国家、剧情与标语文本，无用户历史数据。仓库包含两部分：训练管线（TF-IDF 一元/二元词组、SVD 降至 500 维、每片预存 top-50 余弦近邻）与 Django 应用（搜索自动补全、排序结果、JSON API）。自带 6,248 部影片的 demo 模型，克隆即可运行；近邻数组内存映射，查询中位数约 1 ms。支持 Render/Heroku/Docker 部署。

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

- 训练管线读取 TMDB 形式 CSV，可扩展至 10 万影片规模
- 每片仅存 50 个预计算近邻，50,000 影片模型约 20 MB
- JSON API 提供自动补全、模型状态与健康检查端点
- 推理类可在无 Django 环境下使用，支持年份/体裁/评分过滤

## 适用场景

- 输入喜欢的片名获取 15 部相似影片
- 在自己的影视目录上训练并部署推荐模型
- 从自有代码调用推理类或 JSON API 集成推荐功能

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L6: TF-IDF, SVD and top-K cosine neighbours behind a Django app, with a training pipeline that scales from a few thousan
> L20: Type a film you like, get fifteen that are close to it. Similarity comes from what the films are made of: genres, k
> L24: - **A training pipeline** (`training/train.py`) that turns any TMDB-shaped CSV into a small, fast model directory.

## 星数曲线

```mermaid
xychart-beta
    title "inboxpraveen/Movie-Recommendation-System 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-18", "2026-12-25"]
    y-axis "stars" 247 --> 250
    line [248, 249, 248, 249, 249]
```

2026-11-26 248 → 2026-12-25 249（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7788c6480284` · [字段定义](../../DATASET.md)*
