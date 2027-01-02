# KarthikeyanRanasthala/air-piano

⭐ 10 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KarthikeyanRanasthala/air-piano) · [官网](https://x.com/_iamkarthikeyan/status/2138570770901061777) · 个人维护

**Apple Watch 桌面五指弹琴应用：IMU 识别手指并本地合成琴音**

面向 Apple Watch Series 9 的独立应用：手掌搭在桌面时以 100 Hz 六轴 IMU 检测敲击，经 267 KB 纯 Swift 端上分类器（StandardScaler + Logistic Regression/MLP 集成）识别五指，驱动自研 8 声部 C/Obj-C 加法合成器从表扬声器发声，无需 iPhone 或外部硬件。附带 Finger Lab 供用户录制自家手腕的敲击数据，用 Python/scikit-learn 脚本重训并导出模型。限制：内置模型针对特定手腕与姿态调校，跨姿态准确率较低，需每指校准敲击。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 Hz 六轴 IMU 敲击检测（高通瞬态检测 + 陀螺锁定窗口）
- 267 KB 纯 Swift 端上五指分类器，无 Core ML 依赖
- 自研无锁 8 声部加法合成器，3 种音色与 4 种音阶
- Finger Lab 支持用户自录数据重训模型并跨姿态校准

## 适用场景

- 在 Apple Watch 上用五指敲桌面弹奏音阶与和弦
- 为个人手腕姿态录制数据并导出自定义分类模型
- 作为端上 IMU 机器学习与实时音频合成的参考实现

## 场景标签

 · 领域:可穿戴/音频应用

## 证据(README 行号)

> L5: Rest your hand on any desk and tap thumb through pinky — each finger plays its own piano note straight out of the Wa
> L33: - **On-device 5-finger classifier (`AirPiano/Motion/FingerClassifier.swift`, `AirPiano/Motion/FingerModel.json`)**:

## 星数曲线

```mermaid
xychart-beta
    title "KarthikeyanRanasthala/air-piano 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2027-01-01 9 → 2027-01-02 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1704be428e19` · [字段定义](../../DATASET.md)*
