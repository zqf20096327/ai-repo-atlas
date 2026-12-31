# workflowcad/Workflow-CAD

⭐ 60 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/workflowcad/Workflow-CAD) · [官网](https://workflowcad.github.io/) · 组织维护 · 中文 README

**面向工程师的 agentic CAD 建模系统：自然语言驱动 SolidWorks 生成模型**

Workflow-CAD 是闭环 agentic CAD 建模系统，驱动原生 SolidWorks：动作空间为从特征树与装配关系挖掘的工程师级工作流，每步动作做语义几何引用解析、草图坐标系映射、轮廓预检与失败回滚，动作后观察真实模型状态再决策。附带 200 任务 Workflow-CAD-Bench 基准（文本生成零件/三视图生成零件/运动感知装配三轨）。需 Windows 11 x64 与 SolidWorks 2025，LLM 需支持 tool calling 的 OpenAI 兼容端点；另提供免开发环境的 SolidWorks 一键 Add-in 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以工程师级工作流（非原子 API 调用）为动作空间的闭环 agent
- 200 任务三轨基准：Text-to-part、Three-view-to-part、Motion-aware assembly
- SolidWorks Task Pane 内的 Add-in，支持逐轮特征编辑、自动撤销/版本备份与草图照片导入
- 支持任意 OpenAI 兼容端点（含自托管 vLLM/SGLang）

## 适用场景

- 用自然语言在 SolidWorks 中生成并逐轮编辑零件与机构
- 按工程图纸（三视图 PNG）复现零件模型
- 对 agentic CAD 系统做标准化基准评测
- 为装配体生成带运动检查的功能性装配结构

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L33: **Workflow-CAD** is a closed-loop agentic CAD modeling system that drives native **SolidWorks**. Its action
> L39: **Workflow-CAD-Bench** is a 200-task benchmark for agentic CAD modeling:
> L5: **Paper:** Mining and Simulating Engineer Workflows for Agentic CAD Modeling · Project Page · arXiv · Hugging Face D

## 星数曲线

```mermaid
xychart-beta
    title "workflowcad/Workflow-CAD 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 65
    line [5, 22, 33, 36, 40, 43, 44, 45, 46, 47, 49, 52, 54, 56, 57, 59, 60, 60]
```

2026-12-02 5 → 2026-12-31 60（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `25228ac661b7` · [字段定义](../../DATASET.md)*
