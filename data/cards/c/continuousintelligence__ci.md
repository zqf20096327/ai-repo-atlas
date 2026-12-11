# continuousintelligence/ci

⭐ 97 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/continuousintelligence/ci) · [官网](https://www.continuousintelligence.co.uk) · 组织维护

**时序预测基础模型库：零配置输出带不确定性的预测**

ci-proto 是一个时间序列预测的 Python 包，围绕预训练基础模型提供 `model.forecast` API：接受 PyTorch 张量、NumPy 数组、pandas DataFrame 或 CSV 输入，支持多变量联合预测、缺失数据（NaN 占位）、过去/未来协变量与分类变量、静态特征，输出 0.1–0.9 的九个分位数。模型可从 Hugging Face 仓库、本地目录或 checkpoint 加载并固定版本，可用 tta_overrides 关闭跨序列信息共享。CPU 或 GPU（可用 CUDA 时）本地运行。维护方提供示例数据与演练笔记本，并设有 Design Partner Program 与下一版本等候名单。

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

- 2M+ 步历史上下文的时序基础模型，支持多变量联合预测
- 输出 0.1–0.9 共九个分位数的概率预测
- 支持过去/未来协变量、分类输入与静态特征
- CPU/GPU 本地运行，提供 pip 安装与演练笔记本

## 适用场景

- 用历史需求序列预测未来 24 小时并参考分位数区间做规划
- 多个相关序列（如多家门店销售）联合建模预测
- 带促销计划等未来已知信息的时序预测

## 场景标签

 · 领域:机器学习/时间序列预测

## 证据(README 行号)

> L8: - **2M+ context window.** Process 64× the history of any other time-series foundation
> L30: Pass a PyTorch tensor, NumPy array, pandas DataFrame, or CSV file to `model.forecast`.
> L138: prediction = model.forecast(history, horizon=24)

## 星数曲线

```mermaid
xychart-beta
    title "continuousintelligence/ci 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-11"]
    y-axis "stars" 16 --> 104
    line [23, 51, 62, 69, 74, 78, 80, 81, 82, 84, 86, 87, 88, 90, 92, 93, 95, 96, 97, 97]
```

2026-11-12 23 → 2026-12-11 97（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2b956889117a` · [字段定义](../../DATASET.md)*
