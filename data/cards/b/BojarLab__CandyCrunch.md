# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 是从 LC-MS/MS 数据预测糖链结构的工具包，包含深度学习模型、推理管线与谱图处理工具，配套论文发表于 Nature Methods（Urban et al., 2024）。提供三种使用方式：免安装 Python 的 Windows/macOS 桌面应用（支持右键打开多种质谱原始文件）、Python API（pip 安装），以及 candycrunch_predict 命令行。输出含 SNFG 结构图、标注的 MS² 谱图、候选结构、组间差异分析与 CSV/Excel 导出；支持自定义糖链数据库与多种衍生化模式。要求 Python 3.11+。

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

- 从 Thermo/Waters/SCIEX/Bruker/Agilent 等多种质谱原始文件预测糖链结构
- 桌面应用无需 Python，支持右键菜单打开文件与增量更新
- 输出 SNFG 结构图、标注谱图、候选结构及组间差异分析（火山图、ANOVA）
- 支持自定义糖链数据库（IUPAC-condensed/WURCS/GlycoCT/GlyTouCan ID）

## 适用场景

- 对 LC-MS/MS 糖组学数据批量注释糖链结构
- 无编程背景的实验人员在桌面端分析质谱数据
- 比较不同样本组之间糖链或 motif 的差异表达
- 用 Skyline transition list 定量已知但未被预测到的糖链

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L16: pip install "candycrunch[gui]"

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-18", "2026-12-24"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-25 37 → 2026-12-24 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7a2666676c3b` · [字段定义](../../DATASET.md)*
