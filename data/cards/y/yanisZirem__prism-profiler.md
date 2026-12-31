# yanisZirem/prism-profiler

⭐ 13 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/yanisZirem/prism-profiler) · [官网](https://prism-profiler.univ-lille.fr/) · 组织维护

**为质谱组学研究者提供的本地化组学分析桌面平台**

PRISM 实验室（Inserm U1192，里尔大学）开发的开放组学分析平台的桌面版：与 Web 版同一应用，完全在本地运行、无需上传，面向离线工作或敏感数据场景。功能覆盖表格数据与 mzML/mzXML 导入、预处理（归一化、ComBat 批次校正）、机器学习与深度学习建模（SMOTE 等折内类平衡）、生物标志物分析（SHAP/LIME）、ORA/GSEA 富集、生存分析、MS1 谱图脂质注释与一键 HTML 报告。Windows 提供 bat 脚本安装，macOS/Linux 以纯 Python 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行、无上传限制，适用于敏感数据
- 机器学习（交叉验证）与深度学习（MLP/CNN/RNN）建模，折内 SMOTE/ADASYN 类平衡
- MS1 谱图的脂质/代谢物注释（准确质量+同位素模式），v1.2.9 新增脂质通路富集
- 监测文件夹的 RAW 转换与实时预测，一键 HTML 报告

## 适用场景

- 在本地分析蛋白质组学/代谢组学/RNA-seq 数据而无需上传
- 对组学特征做交叉验证的机器学习建模与 SHAP 特征解释
- 对 MS1 谱图做脂质与代谢物的推定注释并导出矩阵
- 对带随访数据做 Kaplan-Meier 与 Cox 生存分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: **Profiler** is an open omics analysis platform developed at the PRISM Laboratory (Inserm U1192, Université de Lill
> L30: |**AI Modeling**|Machine learning (cross-validated) and deep learning (MLP, CNN, RNN), class balancing inside each 

## 星数曲线

```mermaid
xychart-beta
    title "yanisZirem/prism-profiler 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ad62f9638cdc` · [字段定义](../../DATASET.md)*
