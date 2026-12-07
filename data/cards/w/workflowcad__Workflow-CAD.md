# workflowcad/Workflow-CAD

⭐ 36 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/workflowcad/Workflow-CAD) · [官网](https://workflowcad.github.io/) · 组织维护 · 中文 README

**驱动 SolidWorks 的 agentic CAD 建模系统与 200 任务基准**

Workflow-CAD 是一个闭环 agentic CAD 建模系统的论文官方实现，驱动原生 SolidWorks 生成特征树与装配体；其动作空间为从特征树与装配关系挖掘的工程师级工作流，包含几何引用解析、草绘坐标系映射、预检、几何效果验证与失败回滚，每步之后观察真实模型状态再决策。附带 Workflow-CAD-Bench 三个赛道共 200 任务（文本建零件、三视图建零件、运动装配）及基于 OpenCASCADE 的确定性评分器。仅支持 Windows + SolidWorks 2025（中文 UI），需自备支持 tool calling 的 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 闭环 agent：每步动作后观察真实模型状态并支持失败回滚
- 200 任务基准含三个赛道：Text-to-part、Three-view-to-part、Motion-aware assembly
- 通过 C#/.NET HTTP 服务（端口 5100）驱动原生 SolidWorks COM 自动化
- 几何评分基于 OpenCASCADE，纯 Python 即可离线判分 STEP 文件

## 适用场景

- 从自然语言设计简报生成带原生特征树的 SolidWorks 零件
- 从工程三视图（PNG）重建 3D 零件并自动评分
- 按功能装配简报生成机构装配体并做运动检查
- 复现论文中的 agentic CAD 评测协议

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Workflow-CAD** is a closed-loop agentic CAD modeling system that drives native **SolidWorks**. Its action
> L11: **Workflow-CAD-Bench** is a 200-task benchmark for agentic CAD modeling:
> L19: This repository contains everything needed to build the agent on one Windows PC and run the full

## 星数曲线

```mermaid
xychart-beta
    title "workflowcad/Workflow-CAD 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1 --> 39
    line [4, 5, 22, 33, 36, 36]
```

2026-11-29 4 → 2026-12-07 36（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e1ee8e3b7d2e` · [字段定义](../../DATASET.md)*
