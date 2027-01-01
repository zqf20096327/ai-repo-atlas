# tiheaven/Ps-Comfy-TiHeaveN-CustomNodes

⭐ 47 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tiheaven/Ps-Comfy-TiHeaveN-CustomNodes) · 个人维护 · 中文 README

**在 Photoshop 中调用 ComfyUI 工作流生图的节点与插件组合**

本项目包含两部分：安装到 ComfyUI 的 CustomNodes（仅新增通信路由，无可视化节点）与 Photoshop UXP 插件（迷你版 ComfyUI），二者需配合使用。核心功能是在 Photoshop 内进行局部重绘：PS 选区自动扩展边界、传参至 ComfyUI 执行工作流、支持 K 采样器实时预览、智能对象原位贴回与蒙版生成，图像以无损 PNG(RGBA) 传输。支持多图参考、API KEY 生图、多语言界面。限制：不支持子图（Subgraphs），依赖 Photoshop ≥23.4.0 与 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PS 选区→传参→实时预览→带蒙版原位贴回的核心流程
- 无损 PNG(RGBA) 传输，选区自动扩展边界
- K 采样器实时预览与多图参考（画布/图层/图层+蒙版）
- 内置简体中文、繁体中文、英语多语言界面

## 适用场景

- 在 Photoshop 内用已有 ComfyUI 工作流做局部重绘
- 不打开浏览器即可在 PS 中执行生图并查看队列状态
- 将现有工作流改造成插件可调用、仅暴露关键参数的形式

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L111: Ps-Comfy-TiHeaveN-CustomNodes (ComfyUI Nodes) must be used in conjunction with Ps-Comfy-TiHeaveN-UXP-Plugin (Photo
> L246: Ps-Comfy-TiHeaveN-CustomNodes（ComfyUI 节点）需配合 Ps-Comfy-TiHeaveN-UXP-Plugin（PS 插件）一起使用，主要功能为在Photoshop中进行局部重绘。通过 PS 

## 星数曲线

```mermaid
xychart-beta
    title "tiheaven/Ps-Comfy-TiHeaveN-CustomNodes 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-12-02 48 → 2027-01-01 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `498db7cee0b8` · [字段定义](../../DATASET.md)*
