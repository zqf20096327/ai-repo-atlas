# winxxyu/spindle-fault-benchmark

⭐ 3 · Python · 推送 2026-12-21 · [GitHub](https://github.com/winxxyu/spindle-fault-benchmark) · 个人维护 · 中文 README

**物理信息合成主轴故障数据集上的表格 ML 基准实验**

对 2,000 样本 × 11 特征的合成物理信息主轴故障数据集（4 类）进行端到端表格机器学习基准测试：统一分层 8:1:1 切分、仅训练集标准化、验证/测试严格分离的零泄漏协议，覆盖 LR、多项式/物理残差特征工程、决策树、随机森林、XGBoost 与 PyTorch MLP 共 11 种配置，以 Test Macro-F1 与少数类召回为主指标，并附 EDA、消融与误差分析脚本。面向需要复现实验或对比模型选型的机器学习研究者与工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种模型配置在同一零泄漏测试集上对比
- 物理残差特征与 GBDT 融合实验（5B）
- 含 2 项消融研究与 6 模型共享误差集归因
- 仓库提供 utils.py 统一切分/标准化与指标报告

## 适用场景

- 复现主轴故障诊断的表格模型基准结果
- 对比特征工程与树模型/神经网络在传感器数据上的表现
- 学习零泄漏基准实验协议的组织方式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: > **Benchmark Type**: **Synthetic Physics-Informed Benchmark**
> L13: This benchmark systematically evaluates **4-class early fault diagnosis** for high-speed precision CNC motorized sp
> L76: ### Repository Structure

## 星数曲线

```mermaid
xychart-beta
    title "winxxyu/spindle-fault-benchmark 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b7c0aeaf83e6` · [字段定义](../../DATASET.md)*
