# continuousintelligence/ci

⭐ 103 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/continuousintelligence/ci) · [官网](https://www.continuousintelligence.co.uk) · 组织维护

**面向开发者的时序基础模型库：零配置生成概率预测**

ci-proto 是 Continuous Intelligence 发布的时序预测基础模型，以 Python 包形式提供。用户传入 PyTorch 张量、NumPy 数组、pandas DataFrame 或 CSV 即可获得未来多步预测，输出 0.1–0.9 的九个分位数；支持多变量联合预测、协变量输入、缺失值处理与流式增量更新。上下文窗口可处理 200 万以上历史步长。需 Python 3.10–3.14，本地经 pip 安装后在 CPU 或 GPU 上运行；README 另含 walkthrough/features/RespiCast 示例笔记本。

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

- 2M+ 上下文窗口，支持多变量联合预测与缺失数据（NaN 填充）
- 输出 0.1–0.9 九个分位数的概率预测
- 流式更新：模型保存状态，无需重处理全部历史
- 接受过去/未来协变量与时间戳、频率参数

## 适用场景

- 用历史需求数据预测未来 24 小时的业务指标
- 对多个相关时间序列做联合预测
- 以流式方式对新到达数据做增量预测更新
- 为 ECDC RespiCast 类公共卫生预测任务生成预测

## 场景标签

 · 领域:时间序列/预测

## 证据(README 行号)

> L31: Pass a PyTorch tensor, NumPy array, pandas DataFrame, or CSV file to `model.forecast`.
> L187: prediction = model.forecast(history, horizon=24)

## 星数曲线

```mermaid
xychart-beta
    title "continuousintelligence/ci 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-23"]
    y-axis "stars" 83 --> 104
    line [84, 86, 87, 88, 90, 92, 93, 95, 96, 97, 98, 101, 102, 103, 103]
```

2026-11-24 84 → 2026-12-23 103（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7bf575667b4f` · [字段定义](../../DATASET.md)*
