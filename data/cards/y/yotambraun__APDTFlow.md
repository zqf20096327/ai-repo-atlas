# yotambraun/APDTFlow

⭐ 45 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/yotambraun/APDTFlow) · [官网](https://github.com/yotambraun/APDTFlow) · 个人维护

**基于 Neural ODE 的时间序列预测库：回答指标何时越限**

PyTorch 时间序列预测框架，将时间建模为连续量，提供四个核心 API：常规多步预测、任意实数时刻取值、带校准时间窗的越限时刻预测、按 act-by 日期排序的机队维护排程。内置 Neural ODE（默认）、Transformer、TCN 三种架构，用保形预测校准数值与时间区间，支持多变量传感融合、滚动回测、MASE/CRPS 等指标、TorchScript 导出与 FastAPI 服务示例。面向运维与可靠性团队及研究人员，README 同时给出基准表、适用与不适用场景及实验复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- predict_when/threshold 输出越限时刻及其校准时间窗与 act_by 日期
- predict_at 支持在任意实数时刻（含训练范围外）查询同一模型
- Neural ODE / Transformer / TCN 三种架构与 conformal 校准
- predict_when_fleet 输出按 act-by 排序的机队维护排程 CSV

## 适用场景

- 预测设备指标何时越过阈值以安排维护
- 为机队资产生成按紧急度排序的巡检排程
- 在任意时刻点（含训练范围外）查询序列取值
- 对退化/损耗数据做越限时刻基准审计

## 场景标签

 · 领域:数据科学/时间序列预测

## 证据(README 行号)

> L23: models time as continuous (Neural ODEs), so one trained model answers that question
> L29: |What are the next k values?|`model.predict()`|
> L43: pip install apdtflow

## 星数曲线

```mermaid
xychart-beta
    title "yotambraun/APDTFlow 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-26", "2026-12-03"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-10-31 44 → 2026-12-03 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `db51525e48d4` · [字段定义](../../DATASET.md)*
