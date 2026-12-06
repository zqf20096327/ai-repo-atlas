# TimeCopilot/foundationforecast

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/TimeCopilot/foundationforecast) · [官网](https://docs.timecopilot.dev/foundationforecast) · 组织维护

**时序基础模型统一 Python API：预测、交叉验证与异常检测**

为时序基础模型提供统一接口的 Python 库：一个 FoundationForecast 类、一套数据格式（unique_id/ds/y 三列 DataFrame），所有模型共用 forecast、cross_validation、detect_anomalies 三个方法。支持 18 个模型封装（Chronos、TimesFM、Timestral、TimeGPT、TiRex 等），可传任意 Hugging Face repo_id 或本地 checkpoint；提供 conformal 区间校准、已知未来外生变量、Prophet 适配器。GPU 可用时自动使用。CI 中复现 GIFT-Eval 与 fev-bench 基准做回归测试。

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

- 统一 API 覆盖预测、交叉验证、异常检测，支持 18 个模型封装
- conformal prediction 区间校准（含 PID/ACI 在线方法）
- 已知未来外生变量（X_df）在多个模型 checkpoint 上原生支持
- Prophet 适配器可在现有 Prophet 管线中替换底层模型

## 适用场景

- 用同一套代码在不同时序基础模型之间切换与对比
- 对带节假日、价格等已知未来特征的序列做预测
- 在现有 Prophet 工作流中接入基础模型
- 按 GIFT-Eval/fev-bench 复现基准实验

## 场景标签

 · 领域:时间序列预测/机器学习

## 证据(README 行号)

> L21: **FoundationForecast** removes that friction: one `FoundationForecast` class, one data format, and the same methods
> L49: ## Supported models
> L98: **FoundationForecast** itself is Apache-2.0 regardless of which model you plug in.

## 星数曲线

```mermaid
xychart-beta
    title "TimeCopilot/foundationforecast 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 42
    line [11, 26, 28, 30, 32, 34, 36, 37, 38, 39, 40, 40]
```

2026-11-06 11 → 2026-12-06 40（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1be7541945dc` · [字段定义](../../DATASET.md)*
