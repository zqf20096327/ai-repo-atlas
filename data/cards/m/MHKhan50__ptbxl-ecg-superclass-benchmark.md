# MHKhan50/ptbxl-ecg-superclass-benchmark

⭐ 10 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/ptbxl-ecg-superclass-benchmark) · 个人维护

**PTB-XL 心电五超类多标签分类的 1D CNN/ResNet 基线基准**

面向 PTB-XL 12 导联心电数据的基准研究项目：提供 1D CNN 与 1D ResNet 两种基线模型，预测 NORM/MI/STTC/CD/HYP 五个诊断超类。核心机制包括五种子训练取均值与标准差、患者级 bootstrap 置信区间、验证折上选择并冻结的逐标签决策阈值，以及按置信度保留记录的选择性预测分析。数据不随仓库分发，需通过 CLI 从 PhysioNet 下载；明确声明仅限研究用途、非医疗设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1D CNN 与 1D ResNet 双基线，五种子（17/23/31/47/59）训练并报告均值±SD
- 患者级划分与 1,000 次 bootstrap 置信区间
- 选择性预测：按置信度保留 100%–50% 记录的报告宏 F1
- 提供 Kaggle notebook 一键跑完整实验，CPU/GPU 均可运行

## 适用场景

- 复现 PTB-XL 超类分类基线并对比 CNN 与 ResNet
- 在心电分类研究中评估种子间方差与患者级不确定性
- 用选择性预测分析置信度过滤对宏 F1 的提升

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: **1D CNN and 1D ResNet baselines for multi-label ECG classification on PTB-XL, with seed variation, patient-level in
> L10: The models predict the five PTB-XL diagnostic superclasses: `NORM`, `MI`, `STTC`, `CD` and `HYP`.
> L12: > **Research use only. Not a medical device.** Outputs are model scores against dataset labels. They are not diagno

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/ptbxl-ecg-superclass-benchmark 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ec9f5b7a2267` · [字段定义](../../DATASET.md)*
