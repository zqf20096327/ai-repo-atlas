# BojarLab/CandyCrunch

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/BojarLab/CandyCrunch) · 组织维护

**从 LC-MS/MS 数据预测糖链结构的 Python 包与桌面应用**

CandyCrunch 是一个从液相色谱-串联质谱（LC-MS/MS）数据预测糖链结构的软件包，包含预测模型、推理流程与下游谱图处理工具，配套论文发表于 Nature Methods。提供三种使用方式：免安装 Python 的 Windows/macOS 桌面应用（支持右键打开质谱文件、批量处理、组间比较、SNFG 绘图与 Excel/CSV 导出）、pip 安装的 Python 包，以及 candycrunch_predict 命令行工具。支持多种厂商原始格式与 mzML/mzXML/mgf 等，可通过多个可选参数配置电荷、衍生化、加合离子、保留时间窗口、自定义糖链数据库等。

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

- 从 LC-MS/MS 数据预测糖链结构，含模型与完整推理流程
- 提供 Windows/macOS 桌面应用，无需 Python 或命令行
- 命令行与 Python 包形式，支持批量处理与丰富可选参数
- 支持自定义糖链数据库与 Skyline transition list 定量补充

## 适用场景

- 对 Thermo/Waters/SCIEX/Bruker/Agilent 等原始质谱文件做糖链鉴定
- 多批次运行整合为 feature table 并做组间差异比较
- 导出含 SNFG 图与注释谱图的 MIRAGE 报告

## 场景标签

 · 领域:生物信息学/糖组学

## 证据(README 行号)

> L9: **CandyCrunch** is a package for predicting glycan structure from LC-MS/MS data. It contains the CandyCrunch model, 
> L19: The desktop app runs CandyCrunch on one or several Thermo and Waters .raw, SCIEX .wiff, Bruker and Agilent .d, mzML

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `424cdf7a0178` · [字段定义](../../DATASET.md)*
