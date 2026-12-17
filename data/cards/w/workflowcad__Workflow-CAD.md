# workflowcad/Workflow-CAD

⭐ 46 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/workflowcad/Workflow-CAD) · [官网](https://workflowcad.github.io/) · 组织维护 · 中文 README

**给工程师的 agentic CAD 建模系统与 200 任务基准**

闭环 agentic CAD 建模系统，驱动原生 SolidWorks：动作空间为从特征树与装配关系挖掘的工程师级工作流，每个动作解析语义几何引用、映射草图坐标系、预检并验证几何效果，失败即回滚；agent 每步观察真实模型状态后再决策。附 Workflow-CAD-Bench 基准，含文本建零件、三视图建零件、运动装配三条共 200 任务，以 STEP 交付物按确定性几何 rubric 评分。仅支持 Windows，需已激活的 SolidWorks 与支持工具调用的 OpenAI 兼容端点。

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

- 工程师级工作流动作空间驱动原生 SolidWorks 特征树
- 200 任务基准：文本/三视图建零件与运动装配三轨
- 基于 OpenCASCADE 评估器的确定性几何 rubric 评分
- 任意 OpenAI 兼容端点可用，含自托管服务器

## 适用场景

- 用自然语言设计简报让 agent 在 SolidWorks 中建零件
- 按基准协议对比不同 LLM 的 CAD 建模能力
- 对工程图纸三视图自动建模并按投影评分
- 从装配简报生成含运动检查的机构装配

## 场景标签

 · 领域:工程设计/CAD 自动化

## 证据(README 行号)

> L9: **Workflow-CAD** is a closed-loop agentic CAD modeling system that drives native **SolidWorks**. Its action
> L15: **Workflow-CAD-Bench** is a 200-task benchmark for agentic CAD modeling:
> L40: |OS|Windows 11 x64|SolidWorks COM automation only runs on Windows|

## 星数曲线

```mermaid
xychart-beta
    title "workflowcad/Workflow-CAD 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 49
    line [4, 5, 22, 33, 36, 40, 43, 44, 45, 45]
```

2026-11-29 4 → 2026-12-17 45（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `077108b27db6` · [字段定义](../../DATASET.md)*
