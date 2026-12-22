# Kanaries/ml

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Kanaries/ml) · [官网](https://ml.kanaries.net/docs) · 组织维护

**JS/TS 版 scikit-learn 风格机器学习库：浏览器与 Node.js 直接训练运行**

零依赖的 JavaScript/TypeScript 经典机器学习库，采用 scikit-learn 风格 API，覆盖 93 个估计器与 65 个转换器（对照 scikit-learn 1.5 的覆盖率分别为 78.8% 与 73.9%），功能包括分类、回归、聚类、降维、TF-IDF 文本特征与异常检测。模型经 JSON 序列化后可在浏览器 localStorage、边缘 KV 与 Node.js 间保存恢复；支持 Web Worker/worker_threads 异步执行与子路径导入。面向在浏览器、Node.js 或边缘运行时做表格数据的开发者，无需 Python 后端或原生编译模块。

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

- 93 个估计器与 65 个转换器，通过 scikit-learn fixture 对比测试验证一致性
- model.toJSON()/loadModel() 的 JSON 模型持久化，跨浏览器与 Node.js 使用
- 运行于浏览器、Node.js、Cloudflare Workers/Vercel Edge 等边缘运行时，零运行时依赖
- utils.asyncMode 将同步计算放入 Web Worker/worker_threads 并返回 Promise

## 适用场景

- 在浏览器端直接训练和运行分类、聚类模型
- 在没有 Python 后端的环境中做表格数据回归与异常检测
- 在边缘运行时部署轻量机器学习推理
- 在 JS/TS 项目中做 TF-IDF 文本特征提取与朴素贝叶斯分类

## 场景标签

 · 领域:机器学习/数据科学工具库

## 证据(README 行号)

> L10: **@kanaries/ml** is a zero-dependency classical machine learning library for JavaScript and TypeScript with a **sci
> L16: - **78.8% scikit-learn estimator parity** — 93 estimators and 65 transformers across 30+ modules, verified by fixtu

## 星数曲线

```mermaid
xychart-beta
    title "Kanaries/ml 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-23 23 → 2026-12-22 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e5af1bef33f3` · [字段定义](../../DATASET.md)*
