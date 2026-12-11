# FilTheo/stockcast

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/FilTheo/stockcast) · [官网](https://filotastheodosiou.com/stockcast/) · 组织维护

**把任意模型的预测转成可模拟评估的库存补货决策**

Stockcast 定位为预测与补货决策之间的中间层：接收任意预测模型输出的需求分布，映射为订单，对历史或模拟需求执行仿真，并按成本、服务水平、浪费等业务指标评估结果；确认的策略可用同一套对象投入生产。采用 PyTorch 风格的可子类化组件设计，统一时钟与事件表保证可复现。仅依赖 NumPy、pandas、Matplotlib，需 Python 3.10+，0.1 版建模单库存点、多 SKU 与供应商的离散周期。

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

- 接收任意预测模型，不做预测本身，也不自动搜索最优策略
- 统一时钟的仿真引擎与逐 SKU/日的事件表记录，结果附 manifest 可复现
- 策略/日程/约束/供应商等各有单一基类，可子类化扩展
- 同一需求与初始库存下多候选策略一键公平比较

## 适用场景

- 按补货决策结果而非预测精度来评估不同预测模型
- 回测对比不同提前期、供应商、保质期规则下的库存策略
- 把选定的补货策略接入定时任务在生产环境运行
- 教学与研究中演示从预测到订单的完整流程

## 场景标签

 · 领域:供应链/库存管理/运筹

## 证据(README 行号)

> L22: Stockcast brings this idea to inventory management: it is the layer between
> L112: Stockcast does not forecast, and it does not search for the best policy for
> L156: Stockcast is maintained by our team at the Predictive AI and Digital Shift

## 星数曲线

```mermaid
xychart-beta
    title "FilTheo/stockcast 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-11"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-11 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `52c4a7c0fa19` · [字段定义](../../DATASET.md)*
