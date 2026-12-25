# ghadinehme/CADStudio

⭐ 10 · JavaScript · MIT · 推送 2026-09-02 · [GitHub](https://github.com/ghadinehme/CADStudio) · 个人维护

**面向工程师的 AI 生成 CAD 可编辑参数化建模环境**

Web 端参数化 CAD 环境：将 AI 模型生成的 CadQuery 脚本导入为可编辑的特征树（草图、拉伸、旋转、圆角、阵列），基于 OCCT/CadQuery 内核进行人工修整，再导出为 CadQuery .py、STEP 或 STL 供 AI 模型继续编辑，形成人机交替编辑同一模型的循环。特征与代码逐行一一对应，增量重建只重算变更部分。前端用 Three.js，后端 Flask。导入器目前针对 CADFit 输出的 CadQuery 方言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 生成代码 ⇄ 可编辑特征树 ⇄ CadQuery 代码的双向循环
- 特征与 CadQuery 代码一行对一行映射，导入往返几何误差 < 0.2%
- 完整 B-rep 建模工具集：草图/拉伸/旋转/圆角/抽壳/布尔/阵列/基准面
- 提供 /api/code 与 /api/run_code 端点供 agent 接入

## 适用场景

- 把 AI 生成的 CAD 模型修整为可编辑的参数化特征树
- 在真实 B-rep 内核中继续编辑 STEP/STL 导入的模型
- 搭建人机交替编辑 CAD 模型的 agent 工作流

## 场景标签

 · 领域:CAD/工程设计工具

## 证据(README 行号)

> L3: **An AI-native parametric CAD environment for the web.**
> L23: Studio CAD is built to be that loop. It is an **AI-native CAD environment**:

## 星数曲线

```mermaid
xychart-beta
    title "ghadinehme/CADStudio 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `22245cfcf2a5` · [字段定义](../../DATASET.md)*
