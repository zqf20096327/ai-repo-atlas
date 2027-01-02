# hexsyro/late-delivery-batch-predictor

⭐ 58 · Jupyter Notebook · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/late-delivery-batch-predictor) · 个人维护

**为电商订单批量预测延迟送达风险的 ML 流水线**

从 PostgreSQL 读取订单数据，逐行校验后预测订单是否会晚于预计送达日期，并将带模型版本和时间戳的预测结果写回数据库；同一窗口与模型版本的重复运行默认跳过，(order_id, model_version) 主键防止重复行。采用基于时间的训练/评估切分，校验失败的行写入 rejected_records 并记录原因。README 明确指出当前 v1 模型在 0.50 阈值下 recall 为 0，未达到可部署状态，且包含购后特征需剔除后重训。提供 CLI 命令、cron/Task Scheduler 定时方案与 pytest 测试。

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

- 幂等批量预测：重复运行同窗口自动跳过，--force 覆盖已有结果
- 行级校验：失败行带原因写入 rejected_records，不中断同批有效行
- 基于时间的训练/评估切分，ROC-AUC 0.7188（recall @0.50 为 0）
- 预测、拒绝与状态写入共享事务，失败不留下部分结果

## 适用场景

- 定时批量扫描数据库中处于延迟风险窗口的订单并生成预测
- 需要可重复运行、可审计的 ML 批处理流水线场景
- 作为批式 MLOps 工作流（加载-训练-推理-校验-报告）的学习参考实现

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: The system reads order data from PostgreSQL, validates each row, estimates the probability that an order will arrive
> L12: - **Does the model beat a base-rate baseline?** On the recorded time-based evaluation, the pipeline reached ROC-AUC

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/late-delivery-batch-predictor 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 19 --> 63
    line [22, 47, 51, 57, 60, 59, 58, 58]
```

2026-12-17 22 → 2027-01-02 58（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `67c0d3aea7d4` · [字段定义](../../DATASET.md)*
