# FilTheo/stockcast

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/FilTheo/stockcast) · [官网](https://filotastheodosiou.com/stockcast/) · 组织维护

**给库存管理者的预测→补货决策模拟与评估库**

Stockcast 定位于预测与补货决策之间的接口层：将任意预测模型输出的需求分布映射为订单，在历史或模拟需求上执行仿真，并按成本、服务水平、损耗等业务指标评估结果；同一套对象可从回测进入生产流程。采用 PyTorch 风格的可子类化积木式设计，各策略、约束、供应商均有基类。版本 0.1 只建模单存储点、多 SKU、离散周期；本身不做预测也不搜索最优策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将任意模型的预测映射为订单并仿真执行
- 相同需求与初始库存下一次性对比多个策略
- 结果带 manifest，输入相同即可复现
- 回测组件与生产下单组件为同一套对象

## 适用场景

- 把已有需求预测接到补货决策流程中
- 在相同需求序列下对比不同库存策略
- 将选定策略部署为周期性下单任务
- 研究交货期、供应商、保质期规则对绩效的影响

## 场景标签

 · 领域:供应链/运筹优化

## 证据(README 行号)

> L112: Stockcast does not forecast, and it does not search for the best policy for
> L23: the forecast and the replenishment decision. It maps forecasts from **any

## 星数曲线

```mermaid
xychart-beta
    title "FilTheo/stockcast 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `315e0c551eef` · [字段定义](../../DATASET.md)*
