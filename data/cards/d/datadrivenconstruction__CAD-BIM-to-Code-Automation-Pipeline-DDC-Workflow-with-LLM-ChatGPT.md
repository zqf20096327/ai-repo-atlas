# datadrivenconstruction/CAD-BIM-to-Code-Automation-Pipeline-DDC-Workflow-with-LLM-ChatGPT

⭐ 60 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/datadrivenconstruction/CAD-BIM-to-Code-Automation-Pipeline-DDC-Workflow-with-LLM-ChatGPT) · [官网](https://datadrivenconstruction.io/) · 组织维护

**用 n8n+LLM 从 Revit/IFC/DWG 数据自动生成 Python 分析代码**

基于 n8n 的工作流模板，将 Revit (.rvt)、IFC、AutoCAD (.dwg)、MicroStation (.dgn) 文件通过离线 exe 转换器导出为 Excel 元素数据表、Collada 几何、明细表与 PDF 图纸，再由 ChatGPT 生成项目定制的 Python 代码做体量分组、图表、质检报告等分析，全程可离线运行，不依赖 Autodesk 或 openBIM 工具。面向 BIM/CAD 工程与数据处理人员，通过导入 JSON 工作流并配置转换器路径完成部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 .rvt/.ifc/.dwg/.dgn 转换为 Excel 元素属性矩阵与 .dae 几何
- LLM 按自然语言提示生成定制 Python 分析代码，输出图表与统计
- n8n 工作流支持完全离线运行，无需 Autodesk/openBIM 工具
- 内置带验证规则的质检查看流程

## 适用场景

- 从 Revit 模型按类型汇总体量并生成柱状图
- 对 IFC/DWG 项目数据做质量检查与验证报告
- 不写代码即可从 BIM 模型提取统计与摘要

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: # 🚀 CAD-(BIM)-to-Code Automation Pipeline with LLM (ChatGPT)
> L9: > 🔄 Built for fully offline workflows using n8n + DataDrivenConstruction Converters

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/CAD-BIM-to-Code-Automation-Pipeline-DDC-Workflow-with-LLM-ChatGPT 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 53 --> 61
    line [54, 55, 56, 58, 59, 60, 59, 60, 60]
```

2026-12-03 54 → 2027-01-01 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9ce25014fda9` · [字段定义](../../DATASET.md)*
