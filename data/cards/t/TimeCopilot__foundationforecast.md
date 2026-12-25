# TimeCopilot/foundationforecast

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/TimeCopilot/foundationforecast) · [官网](https://docs.timecopilot.dev/foundationforecast) · 组织维护

**为时序基础模型提供统一 Python API 的预测库**

通过单个 FoundationForecast 类将多个时序基础模型（Chronos、TimesFM、Timestral、TimeH2O、TimeGPT 等）纳入同一 API：统一支持 forecast、cross_validation、detect_anomalies 三个方法，输入为 unique_id/ds/y 三列 DataFrame。提供共形预测区间、已知未来协变量（X_df）支持、Prophet 适配器，模型可按 Hugging Face repo_id 或本地路径加载。GPU 可用时自动使用。各模型权重许可证各异，部分为非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 API 覆盖 19 个时序基础模型的预测、交叉验证与异常检测
- ConformalIntervals 为任意模型校准 level/quantiles 预测区间
- Chronos-2/3、TimesFM-3、TimeGPT 等支持已知未来协变量 X_df
- FoundationProphet 适配器可在现有 Prophet 管线中替换底层模型

## 适用场景

- 用统一接口对比多个时序基础模型在业务数据上的预测表现
- 带节假日、价格等协变量的时间序列预测
- 对时序数据做异常检测与交叉验证
- 复现 GIFT-Eval 基准测试结果

## 场景标签

 · 领域:时间序列/机器学习

## 证据(README 行号)

> L21: **FoundationForecast** removes that friction: one `FoundationForecast` class, one data format, and the same methods
> L51: Every model supports **forecast**, **cross-validation**, and **anomaly detection** through the same API. **Interval

## 星数曲线

```mermaid
xychart-beta
    title "TimeCopilot/foundationforecast 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-22", "2026-12-25"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 42, 42]
```

2026-11-26 37 → 2026-12-25 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e6b864a5a01` · [字段定义](../../DATASET.md)*
