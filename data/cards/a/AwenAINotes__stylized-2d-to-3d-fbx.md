# AwenAINotes/stylized-2d-to-3d-fbx

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AwenAINotes/stylized-2d-to-3d-fbx) · 个人维护 · 中文 README

**面向独立游戏开发者的本地 2D 概念图转 3D FBX 资产管线**

以 AI Agent Skill 形式分发、由 Blender 4.2 CLI 与系统 Python 组成的工具链：读取 2D 游戏概念图，通过程序化硬表面建模、世界度量 box UV 与共享 2K FreeStylized PBR 贴图生成风格化 3D FBX 资产；为 RPG Developer Bakin 生成 4 通道 RGBA mask 与 .def 文件及自定义 .cg 着色器，为 UE5/Unity/Godot 输出标准贴图集。每次导出经空白场景重导入校验贴图缺失并渲染 QC 对比图。v0.2 演进为围绕不可变 asset_spec.json 的 4-agent 工作流。依赖 Blender CLI、Python 3.10+ 与用户自行下载的贴图包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 程序化硬表面建模生成干净拓扑的 FBX（add_box/add_pole/add_lathe_pot 等原语）
- 支持两种目标模式：standard（Blender/UE5/Unity/Godot）与 bakin（含 .def 与自定义着色器）
- 闭环 QC：FBX 空白场景重导入校验 missing_textures==0 并渲染 2D-vs-3D 对比图
- v0.2 提供基于 asset_spec.json 的 4-agent 工作流架构

## 适用场景

- 把 2D 游戏概念图转为可直接导入游戏引擎的风格化 3D 资产
- 为 RPG Developer Bakin 生成带自定义着色器的 PBR 材质 FBX
- 让 AI 编码 agent 按技能说明批量生成建筑、围栏与道具模型

## 场景标签

 · 领域:游戏开发/3D 资产生产

## 证据(README 行号)

> L5: **100% local, zero cloud GPU cost AI Agent Skill & Blender/Python toolkit for turning 2D game concept art into produ
> L101: ### 1. Install as an AI Agent Skill (Antigravity / Claude Code / Cursor / Codex)
> L137: blender --background --python your_asset_build_script.py --python-exit-code 1

## 星数曲线

```mermaid
xychart-beta
    title "AwenAINotes/stylized-2d-to-3d-fbx 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b01f7afdd276` · [字段定义](../../DATASET.md)*
