# Niloy333/eegFloss

⭐ 20 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Niloy333/eegFloss) · 组织维护

**睡眠研究者的 EEG 伪影检测与数据可用性评估库**

面向睡眠研究的 Python 包，用 eegUsability 机器学习模型检测睡眠 EEG 记录中的伪影段落并判定数据可用性，基于 Zmax 可穿戴头带 15 名受试者 127 晚数据训练并经 Wearanize+ PSG 数据外部验证。附带 eegMobility 模型从加速度计数据估计活动量与在床时间（TIB），可与外部睡眠分期分数合并生成去伪影分数、睡眠统计与可视化。仅支持 EDF/BDF 格式，不含内置自动睡眠分期器，对非 Zmax 设备的应用标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- eegUsability ML 模型检测睡眠 EEG 伪影段落并输出数据可用性判定
- eegMobility 模型基于 Zmax 加速度计数据自动检测在床时间（TIB）
- 结合外部睡眠分数生成去伪影睡眠分数与睡眠统计、可视化
- 支持 EDF/BDF 输入，提供 Zmax 之外设备的实验性使用路径

## 适用场景

- 睡眠研究前筛查 Zmax 记录中受伪影污染的段落
- 将已有睡眠分期分数与可用性结果合并生成去伪影分数
- 基于加速度计数据自动确定 Lights Out/Lights On 与在床时长

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **— A Python package to *floss out* artifacts from sleep EEG recordings**
> L20: eegFloss addresses this challenge with *eegUsability*—a machine learning (ML) model designed to detect artifact-con
> L80: - Detects artifacts in sleep EEG data using a chosen eegUsability model.

## 星数曲线

```mermaid
xychart-beta
    title "Niloy333/eegFloss 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1349e718d1b9` · [字段定义](../../DATASET.md)*
