# m-bilal-ahmed/RescueMap-AI

⭐ 18 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/m-bilal-ahmed/RescueMap-AI) · [官网](https://rescuemap-ai.org/) · 个人维护

**给应急响应者的离线灾害报告验证与地图平台**

面向应急响应者与地方团队的灾害响应协调平台：从网络表单、短信、官方数据流（FEMA、USGS 等）接入位置报告，用逻辑回归、随机森林与 DBSCAN 做可靠度评分、来源可信度加权与近重复聚类，结果以 Leaflet 实时地图按验证状态着色展示。离线优先，可运行于单台笔记本或树莓派，无云 API 依赖。LLM 三角测量摘要 Agent 处于设计阶段、尚未实现；已在 FOSS4G NA 2025 展示并发表期刊论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逻辑回归 + 随机森林验证与 DBSCAN 聚类去重，可离线运行于低配硬件
- 按来源可信度加权评分，排名公式 severity × confidence × recency 可审计
- 仪表盘实时展示 Verified Rate KPI 与验证状态标记
- Vercel/Render 托管演示，本地部署完全离线运行

## 适用场景

- 飓风/洪水/野火期间汇总并核验公众与现场队的位置报告
- 在断网环境下用笔记本或树莓派运行灾情地图
- 地方政府与 NGO 自托管并定制灾害响应系统

## 场景标签

 · 领域:应急/地理空间

## 证据(README 行号)

> L19: RescueMap-AI ingests location-based reports from multiple sources, validates them using lightweight machine learnin
> L27: The validation layer uses logistic regression and random forest classifiers: lightweight, explainable, and runnable
> L69: |ML / Validation|Scikit-learn, NLTK (logistic regression, random forest, DBSCAN)|

## 星数曲线

```mermaid
xychart-beta
    title "m-bilal-ahmed/RescueMap-AI 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-24 17 → 2026-12-23 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `438767ee0787` · [字段定义](../../DATASET.md)*
