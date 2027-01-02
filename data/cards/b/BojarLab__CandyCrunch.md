# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 是一个从 LC-MS/MS 数据预测糖链结构的包，包含预测模型、推理管线与下游谱图处理工具，方法学论文发表于 Nature Methods（Urban et al. 2024）。提供三种使用方式：无 Python 的 Windows/macOS 桌面应用（支持右键打开多种原始数据格式）、GUI 版 pip 安装、以及 candycrunch_predict 命令行工具。支持 N/O/脂质/游离糖链类别、多种衍生化与还原端修饰、自定义糖链数据库，结果可导出 CSV/Excel 并生成 MIRAGE 报告。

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

- 从 LC-MS/MS 谱图预测糖链结构，含模型与完整推理管线
- 桌面应用支持 Thermo/Waters .raw、SCIEX .wiff、mzML 等多种文件格式
- 支持 N/O/脂质/游离糖链类别与多种衍生化、还原端修饰参数
- 多批次运行可整合为特征表，含组间差异分析与火山图

## 适用场景

- 对糖组学 LC-MS/MS 数据批量注释糖链结构
- 无需编程用桌面应用直接打开质谱原始文件做预测
- 组学研究中比较不同样本组间糖链或糖基化基序差异
- 用自定义糖链数据库限定或扩展预测范围

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L19: The desktop app runs CandyCrunch on one or several Thermo and Waters .raw, SCIEX .wiff, Bruker and Agilent .d, mzML
> L22: CandyCrunch runs on Python 3.11 or newer (on Intel Macs, Python 3.11 or 3.12, the last versions PyTorch builds for 

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/CandyCrunch 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-12-03 38 → 2027-01-02 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c08bf5c621e9` · [字段定义](../../DATASET.md)*
