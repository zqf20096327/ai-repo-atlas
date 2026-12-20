# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测聚糖结构的深度学习工具包**

提供从串联质谱数据推断聚糖结构的完整流程：包含深度学习模型、推理管线与下游谱图处理工具，配套论文发表于 Nature Methods。交付形态包括三种：免安装 Python 的 Windows/macOS 桌面应用（支持右键打开原始质谱文件、批处理、结果表格与 SNFG 结构图、组间比较与 Excel/CSV 导出）、Python 包（pip 安装，含 GUI 入口），以及 candycrunch_predict 命令行工具。要求 Python 3.11 及以上，CLI 支持文件格式、电离模式、衍生化方式、聚糖数据库、保留时间过滤等大量参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面应用无需 Python，可右键打开 Thermo/Waters .raw、SCIEX .wiff、mzML 等多种质谱文件
- 批量运行汇总为特征表，支持组间差异分析与火山图、Excel 导出
- CLI 提供衍生化、加合离子、还原端修饰、聚糖数据库等约 30 个参数
- CandyCrumbs 标签页可对任意峰列表注释任意聚糖/组成/糖肽

## 适用场景

- 质谱实验后将原始数据文件直接批量注释为聚糖结构
- 多批样本间比较聚糖或基序丰度差异并导出报告
- 用自定义聚糖数据库或 transition 列表补充定量已知聚糖

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L12: No Python or command line needed: download `CandyCrunch-Windows-Setup.exe` (Windows) or `CandyCrunch-macOS.dmg` (ma
> L19: The desktop app runs CandyCrunch on one or several Thermo and Waters .raw, SCIEX .wiff, Bruker and Agilent .d, mzML

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-18", "2026-12-20"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-21 37 → 2026-12-20 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3ff5bb7e87ce` · [字段定义](../../DATASET.md)*
