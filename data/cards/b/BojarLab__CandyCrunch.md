# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 提供 LC-MS/MS 糖链结构预测的模型、推理管线与谱图处理工具，面向糖组学质谱用户。支持 Thermo/Waters .raw、SCIEX .wiff、Bruker/Agilent .d、mzML 等格式输入，输出带 SNFG 结构图、碎片表与候选结构的结果表，多轮运行可整合为特征表并做组间差异检验。分发形式包括 Windows/macOS 桌面安装包、PyPI 包（含 GUI extras）与 candycrunch_predict 命令行；要求 Python 3.11+，macOS 应用未经公证需手动放行。方法发表于 Nature Methods (Urban et al. 2024)。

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

- 从 LC-MS/MS 数据预测糖链结构的深度学习模型与完整推理管线
- 桌面应用无需命令行，支持多种厂商原始格式与 mzML/mgf 等开放格式
- 结果含 SNFG 结构图、注释 MS² 谱图、碎片表与候选结构，可导出 CSV/Excel
- 命令行 candycrunch_predict 提供丰厚的可调参数（电荷、加合物、修饰、色谱类型等）

## 适用场景

- 对 N/O/脂聚糖等糖链的 LC-MS/MS 数据做结构预测与注释
- 多轮运行的糖链定量特征表整合与组间差异分析（火山图/ANOVA）
- 对已知但未被预测到的糖链通过 survey scans 与 transition list 补充定量
- 批量生成 MIRAGE 报告与批次运行质量检查

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L12: No Python or command line needed: download `CandyCrunch-Windows-Setup.exe` (Windows) or `CandyCrunch-macOS.dmg` (ma
> L16: pip install "candycrunch[gui]"

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-27"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-28 38 → 2026-12-27 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `be66ff6777ef` · [字段定义](../../DATASET.md)*
