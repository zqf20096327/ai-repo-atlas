# mojtaba-arvin/demand-forecast-kit

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mojtaba-arvin/demand-forecast-kit) · 个人维护

**面向中小企业的概率化需求预测与补货优化 Python 工具包**

开源 Python 库与 API，将销售与库存历史转为需求分布和补货建议，目标用户为中小企业、产品开发者与研究者。核心机制包括：分位数概率预测、rolling-origin 回测评估、按 SKU 独立选型路由、提前期需求校准、报童订货量计算与库存策略评估。设计为单机可组合原语：SQLite 运行注册表、SHA-256 内容寻址工件、FastAPI 与 CLI 入口、只读 ERPNext 连接器。项目处于早期开发阶段，未建立生产级可靠性目标。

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

- 概率预测默认输出有序分位数而非点估计
- rolling-origin 回测与按 SKU 独立模型路由，带 Seasonal Naive 回退
- 提前期累计需求校准与报童补货量、库存策略成本评估
- FastAPI/CLI 双入口，SQLite 运行注册表与 SHA-256 工件

## 适用场景

- 为销售历史生成带分位区间的需求预测
- 按 SKU 从回测证据中自动选择预测模型
- 根据提前期需求分布计算补货订货量并评估策略成本
- 在本地单机环境建立可复现的预测实验流程

## 场景标签

 · 领域:供应链/需求预测

## 证据(README 行号)

> L5: Demand Forecast Kit is an open-source library and API for turning sales and inventory history into demand distributi
> L7: > **Project status: early development.** The package now includes forecasting, rolling-origin evaluation, adaptive i
> L22: - Represent horizon-aligned, monotone quantile forecasts.

## 星数曲线

```mermaid
xychart-beta
    title "mojtaba-arvin/demand-forecast-kit 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `10146e5614ba` · [字段定义](../../DATASET.md)*
