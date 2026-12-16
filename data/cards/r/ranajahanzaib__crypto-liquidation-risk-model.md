# ranajahanzaib/crypto-liquidation-risk-model

⭐ 3 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ranajahanzaib/crypto-liquidation-risk-model) · 个人维护

**Hyperliquid 永续清算风险研究管线与终端**

面向 Hyperliquid 永续市场的清算风险研究管线与研究终端：从 Hugging Face 上的公开 Parquet 分区拉取 K 线、清算与订单簿数据，以 DuckDB 校验模式，构建因果 1 分钟特征与时间序清洗切分，训练 occurrence/long/short/severe 标签的校准逻辑回归基线；Rust/Axum 提供本地历史观测 API，Next.js 终端展示风险总览、压力热图、清算明细与模型报告。预测接口在未配置已验证生产模型时返回 503。适合量化研究者做可复现的历史研究，不提供实时预测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust CLI 摄取 Parquet 数据，带重试、断点续传与 SHA-256 清单
- 因果 1 分钟特征管线与 horizon-purged 时间序切分
- DuckDB 模式校验与 ROC-AUC/PR-AUC/Brier/ECE 留出评估
- Next.js 研究终端含压力热图、清算明细与 CSV 导出

## 适用场景

- 研究 Hyperliquid 永续清算的历史风险特征
- 训练并评估带时间序清洗切分的基线模型
- 本地浏览清算活动、压力热图与数据健康状态

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Historical liquidation-risk research terminal and data pipeline for venue-aware Hyperliquid perpetual markets.
> L5: The system ingests public Hydromancer Hyperliquid Reservoir Parquet partitions, validates schemas with DuckDB, build
> L14: - **Historical-observation API (`crates/api`)**: Rust Axum service exposing `/health`, `/api/v1/history`, `/api/v1/

## 星数曲线

```mermaid
xychart-beta
    title "ranajahanzaib/crypto-liquidation-risk-model 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d2bdc5d2ca7f` · [字段定义](../../DATASET.md)*
