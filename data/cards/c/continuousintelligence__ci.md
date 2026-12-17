# continuousintelligence/ci

⭐ 103 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/continuousintelligence/ci) · [官网](https://www.continuousintelligence.co.uk) · 组织维护

**时序基础模型库：输入历史数据即生成概率预测**

ci-proto 是一个时间序列预测基础模型，以 Python 包形式提供，支持零样本预测。读取 PyTorch 张量、NumPy 数组、pandas DataFrame 或 CSV 输入，输出 0.1–0.9 间九个分位数的预测值。支持多变量联合预测、缺失数据、过去/未来协变量与静态特征，2M+ 步上下文窗口。可在 CPU 或 GPU 上本地运行，自动使用 CUDA（如可用）。README 还列出 fev-bench、CAFE 与 ECDC RespiCast 上的结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零样本时序预测，支持 2M+ 步历史上下文
- 输出 0.1–0.9 九个分位数的概率预测
- 支持多变量联合预测、缺失数据（NaN）与协变量/静态特征
- CPU 与 GPU 均可本地运行，同一 Python API

## 适用场景

- 对销售、客流等时序数据做未来多步预测
- 为业务决策生成带不确定性区间的预测
- 利用多个相关序列互相辅助预测（如多家门店）

## 场景标签

 · 领域:时间序列/预测

## 证据(README 行号)

> L31: Pass a PyTorch tensor, NumPy array, pandas DataFrame, or CSV file to `model.forecast`.
> L159: prediction = model.forecast(history, horizon=24)

## 星数曲线

```mermaid
xychart-beta
    title "continuousintelligence/ci 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 76 --> 104
    line [78, 80, 81, 82, 84, 86, 87, 88, 90, 92, 93, 95, 96, 97, 98, 101, 102, 102]
```

2026-11-18 78 → 2026-12-17 102（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `255fb8778e39` · [字段定义](../../DATASET.md)*
