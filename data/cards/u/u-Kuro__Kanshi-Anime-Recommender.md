# u-Kuro/Kanshi-Anime-Recommender

⭐ 41 · Svelte · 推送 2026-12-22 · [GitHub](https://github.com/u-Kuro/Kanshi-Anime-Recommender) · [官网](https://kanshi-alpha.vercel.app) · 个人维护

**动漫/漫画/小说推荐系统：基于 AniList 账号生成个性化榜单**

提供网页版与 Android 应用的动漫、漫画、小说推荐系统，另覆盖韩漫、轻小说、国产漫画与短篇。用户输入 AniList 用户名后，系统读取其完整观看/阅读历史与评分，与内置数千条目的目录交叉比对，按类型与标签构建偏好画像，可选拟合年份与社区评分两条趋势线，对全目录打分并按三档匹配层级输出排名，每次打开时依据时间戳判断是否重新同步，并向用户展示算法预测的平均误差百分比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 AniList 账号自动拉取历史并按时间戳增量同步
- 基于类型与标签相关度加权构建个人偏好画像
- 可选拟合年份与社区评分趋势模型参与打分
- 三档匹配层级分类并展示预测误差百分比

## 适用场景

- 获取下一步值得观看/阅读的个性化排名列表
- 借内置目录发现与已看作品同类型的续作或衍生作
- 查看算法对自身品味的拟合准确度

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L21: A system that connects to a user's anime tracking account, studies everything they've seen, and produces a personal
> L25: The user enters their username from AniList (a popular anime and manga tracking site). It pulls their entire histor
> L57: # How the Recommendation Algorithm Works

## 星数曲线

```mermaid
xychart-beta
    title "u-Kuro/Kanshi-Anime-Recommender 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-19 41 → 2026-12-23 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2bd520470639` · [字段定义](../../DATASET.md)*
