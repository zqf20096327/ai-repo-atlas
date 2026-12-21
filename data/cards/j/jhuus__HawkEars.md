# jhuus/HawkEars

⭐ 18 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jhuus/HawkEars) · 个人维护

**检测音频录音中鸟类与两栖动物声音的桌面应用**

HawkEars 是一个声学检测桌面应用，训练模型可识别加拿大及美国北部的 381 种鸟类和 15 种两栖动物。提供 GUI（项目管理、分析、频谱图审阅与回放、导出报告）、CLI（批量分析与脚本化流程）和 Python API 三种接口。支持按地点和日期过滤罕见物种、多模型集成（1-6 个）调节速度与准确度，输出 Audacity/Raven/CSV 格式标签。安装方式包括 Windows 安装包（仅 GUI）与 pip（GUI/CLI/API）。仓库含源码与训练模型，不含训练数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 381 种鸟类与 15 种两栖动物，含物种完整类列表
- GUI/CLI/API 三种接口，支持批量分析与审阅队列
- 可安装 BirdNET 与 BirdCODE 模型做多模型集成与加权
- 输出 Audacity、Raven、CSV 标签格式

## 适用场景

- 批量分析野外录音并审阅鸟类检测结果
- 生态学研究中导出声学标签与汇总报告
- 校正识别结果并保留项目审阅历史

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L4: HawkEars is a desktop application for detecting bird and amphibian sounds in audio recordings and reviewing the resu
> L10: - Graphical user interface (GUI) for managing projects, analyzing recordings, reviewing detections and exporting re

## 星数曲线

```mermaid
xychart-beta
    title "jhuus/HawkEars 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c4d8752a58c2` · [字段定义](../../DATASET.md)*
