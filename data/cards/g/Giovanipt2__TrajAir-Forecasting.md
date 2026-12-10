# Giovanipt2/TrajAir-Forecasting

⭐ 3 · Jupyter Notebook · 推送 2026-12-06 · [GitHub](https://github.com/Giovanipt2/TrajAir-Forecasting) · 组织维护

**为无塔台机场预测小型飞机未来两分钟的航迹**

课程研究项目：基于 TrajAir 数据集（Pittsburgh–Butler 机场 111 天 ADS-B 与地面风记录），用最后 11 秒航迹每 10 秒预测未来 120 秒的位置。在同一协议下比较七种模型（匀速物理外推、Ridge、k-NN、LightGBM、MLP、GRU、Transformer），并组合为等权集成；按场景划分数据、测试集锁定、3 种子与 bootstrap 给出区间判定。数据不在仓库内，需通过命令下载约 640 MB。附回放应用展示模型对真实交通的预测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七类模型（物理、线性、k-NN、梯度提升树、MLP、GRU、Transformer）统一协议对比
- 等权集成：三网络加 LightGBM 在锁定测试集上评估
- 按场景划分数据、测试集锁定、bootstrap 区间与配对差异检验
- 含 Optuna 超参搜索与 Streamlit 回放应用

## 适用场景

- 复现无塔台机场航迹预测的基线与深度学习对比实验
- 为通用航空场景研究碰撞告警的输入模型
- 学习时间序列预测的评估协议设计（场景划分、锁定测试集）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Where will a small aircraft be in the next two minutes? From the last 11 seconds of its track and the surface wind, 
> L17: **The question.** *Under the same inputs and the same evaluation, how far does each family of models go (physics, c

## 星数曲线

```mermaid
xychart-beta
    title "Giovanipt2/TrajAir-Forecasting 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cfbb6eee1169` · [字段定义](../../DATASET.md)*
