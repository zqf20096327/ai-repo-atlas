# mayaradaher/challenge-Amazon

⭐ 30 · Jupyter Notebook · MIT · 推送 2026-11-08 · [GitHub](https://github.com/mayaradaher/challenge-Amazon) · [官网](https://amazonchallenge-122629525979.southamerica-east1.run.app) · 个人维护

**分析 Amazon 购买数据并生成 AI 图书推荐的 Dash 应用**

基于 Plotly Dash 构建的 Amazon 购买数据仪表盘，处理超过 300 MB 的数据库（转换为 Parquet 格式以加快加载）。包含三个页面：2018-2022 年购买概览（交互式年度筛选）、用户人口统计分析（性别、年龄、教育、收入、地理分布），以及通过 Groq API 调用 GPT-OSS 20B 模型基于用户画像与购书历史生成个性化图书推荐的页面。本地运行需配置 Groq API key，免费使用受 Groq 请求与 token 限制。曾获 Plotly App Challenge 2024 奖项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Groq API 调用 GPT-OSS 20B 生成个性化图书推荐
- 300+ MB 数据库转换为 Parquet 格式优化加载
- 购买趋势交互式筛选与用户人口统计分析
- 使用 uv 管理依赖并本地运行

## 适用场景

- 交互式探索 Amazon 购买数据的年度趋势
- 按用户画像和购书历史获取图书推荐
- 作为 Plotly Dash 数据应用的示例参考

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6:  The app, designed to analyze Amazon purchases, handles a database exceeding 300 MB. To optimize performance, extens
> L28: - **AI Book Recommendation**: Recognizing the importance of books as the primary product sold, a dedicated page for

## 星数曲线

```mermaid
xychart-beta
    title "mayaradaher/challenge-Amazon 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `82c539608cb0` · [字段定义](../../DATASET.md)*
