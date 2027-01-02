# Eignex/kumulant

⭐ 14 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Eignex/kumulant) · [官网](https://eignex.com/docs/kumulant) · 组织维护

**Kotlin/KMP 流式机器学习库：在线回归、bandit、sketch 与统计**

Kotlin 多平台流式机器学习库，所有模型在线运行：数据边到边更新、随时读取结果、内存占用有界，支持独立分片快照合并并标注精确/近似。覆盖在线回归与分类（OLS、逻辑回归、softmax、朴素贝叶斯、决策树、随机森林）、多臂与上下文 bandit、异常评分、事后校准及流式统计（分位 sketch、基数估计、变化检测等）。运行于 JVM（Java 17+）及 Linux/macOS/Windows/iOS 原生平台。通过 Maven Central 引入，API 文档基于 Dokka。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在线流式模型：回归/分类、bandit、异常评分、校准
- sketch 家族：DDSketch、t-digest、HyperLogLog、heavy-hitter
- spec 层组合与跨进程快照合并，标注精确/近似合并
- 三种并发模式（默认单线程/Relaxed/Strict/HighWrite）

## 适用场景

- 对持续数据流做在线回归与预测评估
- 用多臂/上下文 bandit 做在线决策
- 分布式分片下合并流式统计快照
- 遥测数据的分位数与基数估计

## 场景标签

 · 领域:机器学习/数据流处理

## 证据(README 行号)

> L14: Kumulant is a Kotlin multiplatform library for streaming machine
> L21: It covers online regression and classification (OLS, logistic, softmax,
> L27: predictions as they come in. Everything runs on the JVM (Java 17+) and on native

## 星数曲线

```mermaid
xychart-beta
    title "Eignex/kumulant 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e271d7ec61a0` · [字段定义](../../DATASET.md)*
