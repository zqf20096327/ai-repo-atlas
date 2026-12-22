# hexsyro/late-delivery-batch-predictor

⭐ 59 · Jupyter Notebook · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/late-delivery-batch-predictor) · 个人维护

**批量预测电商订单是否会延迟送达，结果存回 PostgreSQL**

一个可重复运行、幂等的批处理预测系统：从 PostgreSQL 读取订单数据，逐行校验，估算订单晚于预计送达日到达的概率，并带模型版本与时间戳写入预测结果；运行状态与行数记入 batch_runs 表，校验失败行写入 rejected_records。使用基于时间的训练/评估切分防止数据泄漏，(order_id, model_version) 主键防止重复写入。README 明确指出 v1 存在数据泄漏特征且阈值下 recall 为 0，不可直接部署，定位为个人展示 batch-ML 工作流的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scikit-learn Pipeline 统一训练与预测的预处理转换
- 基于时间的训练/评估切分，并披露数据泄漏问题
- (order_id, model_version) 主键与 ON CONFLICT 实现幂等重跑
- 支持 cron/Task Scheduler 定时调度与运行级摘要报告

## 适用场景

- 定时批量评分新的订单窗口并记录运行状态
- 对失败的输入行保留原因以便审计
- 练习完整的 batch-ML 流程：加载、训练、推理、校验

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: The system reads order data from PostgreSQL, validates each row, estimates the probability that an order will arrive
> L7: This project demonstrates a practical batch-ML workflow: data loading, model training, scheduled inference, validati

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/late-delivery-batch-predictor 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 19 --> 63
    line [22, 47, 51, 57, 60, 59]
```

2026-12-17 22 → 2026-12-22 59（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fe5e96db55fa` · [字段定义](../../DATASET.md)*
