# relflow/relflow

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/relflow/relflow) · [官网](http://relflow.ai) · 组织维护

**面向预测任务的关系型/嵌套数据预测建模框架**

基于 PyTorch 的预测建模框架：用户用带类型的 Python schema 描述记录、关联关系与预测目标，框架据此构建模型，在训练中同时学习特征与预测，无需独立的特征工程流程。支持嵌套记录与关联表数据、流式训练与推理、批量预测与 HTTP 实时服务，提供 small/medium 预设。要求 Python 3.12+，以 pip/uv 安装，Apache-2.0 许可。README 中含与 TabPFN 系列的基准对比记录。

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

- 类型化 Python schema 同时描述数据契约与模型架构
- 支持嵌套记录与关系数据，特征在模型内部学习
- 支持从磁盘/云存储流式训练大批量数据集
- 提供批量预测与实时 HTTP serving，随模型携带词表与归一化器

## 适用场景

- 从客户使用记录与工单预测 90 天内流失概率
- 基于销售历史与促销计划做需求预测
- 信用申请与征信账户数据上的违约风险预测
- 传感器读数与工单记录上的设备故障预测

## 场景标签

 · 领域:机器学习/预测建模

## 证据(README 行号)

> L22: relflow is a predictive modeling framework, intended for any predictive task.
> L40: - **Flexible.** Predict probabilities, numbers, or several outcomes together.

## 星数曲线

```mermaid
xychart-beta
    title "relflow/relflow 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-22"]
    y-axis "stars" 23 --> 32
    line [24, 26, 28, 29, 30, 31, 31]
```

2026-11-23 24 → 2026-12-22 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8199077cd73c` · [字段定义](../../DATASET.md)*
