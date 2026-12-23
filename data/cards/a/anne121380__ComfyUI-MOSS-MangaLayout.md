# anne121380/ComfyUI-MOSS-MangaLayout

⭐ 3 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/anne121380/ComfyUI-MOSS-MangaLayout) · [官网](https://civitai.com/models/3082370/moss-image-manga-layout-workflow-multi-panel-and-text-rendering-comfyui) · 个人维护 · 中文 README

**给 ComfyUI 用户做漫画分镜编辑并编译成 MOSS-Image 布局提示词**

ComfyUI 自定义节点集，含可视化分镜编辑器与结构化提示词编译器：在画布上拖拽/缩放分格（支持网格吸附、异形格、层级），将每格的人物、景别、背景、台词与气泡编译为 MOSS-Image 可用的布局提示词。支持人物状态分层与服装跨格继承、单格重画（遮罩保护气泡）、人物卡与布局 JSON 导入导出、提示词预览与越界/重叠告警。通过 git clone 安装到 custom_nodes，依赖 ComfyUI 0.48+，需自备 MOSS-Image 的 UNET/CLIP/VAE 模型文件。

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

- 画布内自由拖拽分格并自动编译为布局提示词
- 人物状态分层：身份/服装/动作/表情/视线分开存，服装跨格继承
- 单格重画返回 panel_mask，气泡保护区贴回不被覆盖
- 提示词预览与越界、错格、重叠、超长提醒

## 适用场景

- 在 ComfyUI 里生成多格漫画整页
- 跨格保持同一角色人设不跑偏
- 只重画某一格而不影响整页其他分格
- 写中文剧本分镜并排入气泡对白

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: > 给 MOSS-Image 用的**漫画分镜编辑器**与**结构化提示词编译器**。
> L4: > 在 ComfyUI 里拖分格排分镜，自动编译成模型能读懂的布局提示词。
> L59: |**结构化提示词编译**|将每格的人物、景别、场景、台词编译为 MOSS 可用的布局提示词|

## 星数曲线

```mermaid
xychart-beta
    title "anne121380/ComfyUI-MOSS-MangaLayout 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5ba1fbe8f340` · [字段定义](../../DATASET.md)*
