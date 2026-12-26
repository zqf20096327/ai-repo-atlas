# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 是一个从 LC-MS/MS 数据预测糖链结构的软件包，包含模型、推理流程与下游谱图处理工具，对应论文发表于 Nature Methods。提供三种使用方式：免 Python 的 Windows/macOS 桌面应用（右键打开 Thermo .raw、SCIEX .wiff、mzML 等格式）、pip 安装的 GUI（candycrunch_gui）与命令行 candycrunch_predict。输出带 SNFG 图示的结果表、片段表与候选结构，支持多样本特征表整合、组间比较分析、自定义糖链数据库与 MIRAGE 报告导出。要求 Python 3.11+。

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

- 从 LC-MS/MS 谱图预测糖链结构，含模型与完整推理流程
- 桌面应用免代码运行，支持 Thermo/Waters/SCIEX/Bruker/Agilent 等多种原始与开放格式
- 多样本特征表整合与组间差异分析（差异表达/ANOVA+Tukey）
- 支持自定义糖链数据库与 Skyline transition list 补充定量

## 适用场景

- 对 LC-MS/MS 糖组学数据批量注释糖链结构
- 比较不同样品组之间糖链或基序的差异
- 无编程背景通过桌面应用分析质谱糖链数据
- 用 transition list 对已知糖链做补充定量

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L12: No Python or command line needed: download `CandyCrunch-Windows-Setup.exe` (Windows) or `CandyCrunch-macOS.dmg` (ma
> L16: pip install "candycrunch[gui]"

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-27 38 → 2026-12-26 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3982c92b9f3c` · [字段定义](../../DATASET.md)*
