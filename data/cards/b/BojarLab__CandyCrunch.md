# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 是一个从 LC-MS/MS 数据预测糖链结构的包，包含深度学习模型、推理管线与下游谱图处理工具，方法论文发表于 Nature Methods。提供三种使用形式：Windows/macOS 桌面应用（免 Python，右键打开原始文件）、pip 安装的 GUI 应用、以及 candycrunch_predict 命令行。输入支持 Thermo/Waters .raw、SCIEX .wiff、Bruker/Agilent .d、mzML 等格式，输出带 SNFG 结构图、碎片表与候选结构的结果表，支持批量特征表、组间比较分析、CSV/Excel 导出与 MIRAGE 报告。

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

- 从 LC-MS/MS 数据预测糖链结构，含模型与完整推理管线
- 提供 Windows/macOS 桌面安装包，免 Python 与命令行
- 命令行 candycrunch_predict 提供约 30 个可调参数（模式、加合物、修饰、数据库等）
- 结果带 SNFG 结构图、MS² 谱图标注、特征表与组间统计比较

## 适用场景

- 对 Thermo/SCIEX 等原始质谱文件做糖链结构预测
- 批量处理多批次数据并生成特征表与火山图比较组间差异
- 导出 CSV/Excel 结果与 MIRAGE 标准报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L12: No Python or command line needed: download `CandyCrunch-Windows-Setup.exe` (Windows) or `CandyCrunch-macOS.dmg` (ma
> L16: pip install "candycrunch[gui]"

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-18", "2026-12-19"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-20 37 → 2026-12-19 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d1d923ad93b6` · [字段定义](../../DATASET.md)*
