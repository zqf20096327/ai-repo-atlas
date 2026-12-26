# Kanaries/ml

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Kanaries/ml) · [官网](https://ml.kanaries.net/docs) · 组织维护

**面向 JS/TS 开发者的 scikit-learn 风格机器学习库**

零依赖的 JavaScript/TypeScript 经典机器学习库，提供 scikit-learn 风格 API：覆盖 93 个估计器与 65 个转换器，涵盖分类、回归、聚类、降维、TF-IDF 文本特征与异常检测。模型可通过 JSON 序列化在浏览器 localStorage、边缘 KV 与 Node.js 间保存恢复；支持 Web Worker/worker_threads 异步执行，可运行于浏览器、Node.js 及 Cloudflare Workers、Vercel Edge 等边缘运行时，无需 Python 后端或 node-gyp 原生编译。面向在 JS 环境处理表格数据的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 scikit-learn 1.5 中 78.8% 估计器与 73.9% 转换器，并有 fixture 一致性测试
- Pipeline 与 ColumnTransformer 组合式流水线，model.toJSON()/loadModel() 跨环境序列化
- 含 HistGradientBoosting、XGBoost 风格、IsolationForest、DBSCAN/HDBSCAN 等算法实现
- 发布 llms.txt、agent catalog.json 与搜索端点供编码代理读取

## 适用场景

- 在浏览器或 Node.js 中做表格数据的分类、回归与聚类
- 无 Python 后端的前端异常检测（IQR/Z-score/Isolation Forest）
- 在边缘运行时部署训练好的 JSON 模型
- RFM 客户分群等交互式分析工具

## 场景标签

 · 领域:机器学习/数据科学

## 证据(README 行号)

> L10: **@kanaries/ml** is a zero-dependency classical machine learning library for JavaScript and TypeScript with a **sci
> L31: `@kanaries/ml` focuses on **classical tabular, clustering, anomaly-detection, and text ML** — the scikit-learn side
> L35: |**@kanaries/ml**|Classical ML with a scikit-learn-style API (zero deps, pure TS)|You work with tabular data, clust

## 星数曲线

```mermaid
xychart-beta
    title "Kanaries/ml 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c0ecb572b006` · [字段定义](../../DATASET.md)*
