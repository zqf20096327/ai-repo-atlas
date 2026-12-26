# Sandflow-ai/sand3d

⭐ 3,137 · HTML · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Sandflow-ai/sand3d) · [官网](https://sandflow.ai/sand3d/) · 组织维护

**供 LLM 生成程序化 3D 模型的 Python 库**

基于 Blender bpy 的 Python 库，以短程序形式描述 3D 对象：轮廓、实体、编辑、关节与装配，以及自然形态（草、苔藓、树、水、岩石）。每个零件以命名方式访问，程序确定性可复现，token 用量较 Blender Python/CadQuery 更少。一次调用导出 GLB、URDF、USD、IFC、OBJ、STL 六种格式；docs/api.md 可放入系统提示供 LLM 使用，另在 Hugging Face 提供 6 个 CC BY 4.0 数据集。通过 pip 安装，需 Python 3.11 或 3.13 配 bpy 4.5/5.2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以短程序描述 3D 对象，零件命名访问、确定性构建
- 一次调用导出 GLB/URDF/USD/IFC/OBJ/STL
- 提供 docs/api.md 与 llms.txt 供 LLM 在提示中读取
- Hugging Face 提供 6 个程序化 3D 数据集（CC BY 4.0）

## 适用场景

- 让 LLM 按文字描述生成可导出的 3D 模型程序
- 为机器人仿真生成带关节的 URDF/USD 资产
- 生成 BIM 工作流可用的 IFC 几何
- 批量构建程序化的自然场景元素（植被、岩石）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **3D modeling in Python, built for LLMs.**
> L7: sand3d is a Python library for writing 3D objects as short programs: profiles, solids,
> L112: Put docs/api.md in the system prompt: the rules of the vocabulary, every

## 星数曲线

```mermaid
xychart-beta
    title "Sandflow-ai/sand3d 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2261 --> 3216
    line [2340, 2372, 2389, 2396, 2427, 2453, 2477, 2493, 2506, 2518, 2529, 2570, 2581, 2586, 2592, 2598, 2610, 2692, 2757, 2777, 2787, 2805, 2825, 2838, 2906, 3090, 3137]
```

2026-11-27 2,340 → 2026-12-26 3,137（+797）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `35b83c874ace` · [字段定义](../../DATASET.md)*
