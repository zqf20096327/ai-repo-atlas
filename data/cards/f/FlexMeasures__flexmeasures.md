# FlexMeasures/flexmeasures

⭐ 226 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/FlexMeasures/flexmeasures) · [官网](https://flexmeasures.io) · 组织维护

**给 EMS 开发者提供能源资产调度与预测优化的引擎**

面向能源管理系统（EMS）的开源调度与优化引擎，为电池、电动车、供暖制冷等柔性资产提供实时运行的预测（forecasting）与调度优化（scheduling）。基于 timely-beliefs 框架建模多来源数据的单位、时间分辨率与不确定性；提供 API/CLI 读取时序数据、插件机制接入第三方数据源（ENTSO-E、OpenWeatherMap、OpenADR）、多租户支持及后端 UI 展示资产地图与数据图表。采用 Apache2.0 许可，是 LF Energy 的孵化项目。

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

- 多资产、多商品、价值叠加的能源优化调度能力
- 基于 timely-beliefs 框架自动转换单位与时间分辨率并建模不确定性
- 插件机制接入第三方数据源与协议（ENTSO-E、OpenADR 等）
- 多租户支持与带图表的后端 UI

## 适用场景

- 为我的 EMS 产品集成调度与优化功能
- 管理电池、电动车、暖通等多种柔性资产的能源优化
- 在没有内部优化算法团队的情况下快速上线预测与调度服务

## 场景标签

 · 领域:能源/工业软件

## 证据(README 行号)

> L49: - Forecasting for the upcoming hours
> L50: - Schedule optimization for flexible assets
> L45: FlexMeasures is designed to make decisions based on data in an automated way. Data pipelining and dedicated machine

## 星数曲线

```mermaid
xychart-beta
    title "FlexMeasures/flexmeasures 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 217 --> 227
    line [218, 219, 220, 219, 220, 221, 222, 223, 224, 225, 226, 226]
```

2026-12-03 218 → 2027-01-02 226（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3ef956a8c1f1` · [字段定义](../../DATASET.md)*
