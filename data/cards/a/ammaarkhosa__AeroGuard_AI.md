# ammaarkhosa/AeroGuard_AI

⭐ 4 · Python · 推送 2026-12-11 · [GitHub](https://github.com/ammaarkhosa/AeroGuard_AI) · 个人维护

**航空发动机剩余寿命预测研究原型：RUL 估计与健康分类仪表盘**

基于 NASA PHM08 涡扇发动机数据的研究原型，从仿真观测中估计剩余使用寿命（RUL）并对发动机健康状态做三级分类（Critical/Warning/Healthy）。训练六种 scikit-learn 模型族（线性/决策树/随机森林/SVR/近邻等），配 Streamlit 仪表盘提供机队概览、传感器诊断、单条与批量推理（CSV 上限 10,000 行/5MB）及模型对比分析。明确声明仅供教学，不用于真实航空维护决策。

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

- 六种模型族的可复现训练管线，输出 15 条完整流水线与校验清单
- Streamlit 仪表盘：机队概览、传感器诊断、批量推理、模型对比
- 基于 NASA PHM08 数据：174 台训练引擎、44 台留出引擎评测
- 按工况学习的标准化预处理与五折引擎分组交叉验证

## 适用场景

- 教学演示预测性维护的完整建模与评估流程
- 复现 RUL 回归与健康分类基准实验
- 手动输入或上传 CSV 做离线推理与传感器诊断

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: AeroGuard AI estimates remaining useful life (RUL) and classifies engine health from simulated turbofan observations
> L9: The full experiment uses 174 training engines and 44 held-out engines from NASA's PHM08 run-to-failure training memb

## 星数曲线

```mermaid
xychart-beta
    title "ammaarkhosa/AeroGuard_AI 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-27 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3080246a7b4f` · [字段定义](../../DATASET.md)*
