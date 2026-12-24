# u-Kuro/Kanshi-Anime-Recommender

⭐ 41 · Svelte · 推送 2026-12-22 · [GitHub](https://github.com/u-Kuro/Kanshi-Anime-Recommender) · [官网](https://kanshi-alpha.vercel.app) · 个人维护

**面向动漫画轻小说爱好者的个性化推荐系统（网页与安卓应用）**

用户输入其 AniList 用户名，系统拉取其全部评分历史，与内置的数千条动漫画与小说目录交叉比对，基于个人口味训练的评分算法（XGBoost）生成按匹配度排序的推荐列表，并随 AniList 数据变化自动更新。算法流程包括去重、基于类型与标签构建偏好画像、低置信偏好降权、可选趋势模型拟合、目录打分与分层（强/可能/弱匹配），并向用户展示算法的平均误差百分比。提供网页版（Solid.js、Vercel）与安卓 APK 两种交付形式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 AniList 账户拉取全部观看/阅读历史并自动同步更新
- 基于类型与标签相关度构建个人偏好画像并打分全目录
- XGBoost 机器学习版本（Alpha）与规则评分版本并存
- 向用户报告预测评分的平均误差以展示算法贴合度

## 适用场景

- 根据我在 AniList 上的历史获取下一部该看的动画清单
- 同时获得漫画、轻小说、韩漫等跨媒介的个性化推荐
- 通过算法给出的准确率判断推荐是否值得参考

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L28: A system that connects to a user's anime tracking account, studies everything they've seen, and produces a personal
> L32: The user enters their username from AniList (a popular anime and manga tracking site). It pulls their entire histor
> L7:  XGBoost/Wasm ML · Solid.js Web · Rust + Kotlin (UniFFI) Android

## 星数曲线

```mermaid
xychart-beta
    title "u-Kuro/Kanshi-Anime-Recommender 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-19 41 → 2026-12-24 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e0ce7c90d946` · [字段定义](../../DATASET.md)*
