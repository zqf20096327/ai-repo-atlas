# MIKOU306/ComfyUI-MOSS-Layout-UI

⭐ 24 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/MIKOU306/ComfyUI-MOSS-Layout-UI) · 个人维护 · 中文 README

**给 ComfyUI/MOSS-Image 用户的可视化海报排版节点插件**

ComfyUI 自定义节点集，含三个节点：画布上拖框排版、元素管理与标准提示词整理，将布局编译为 MOSS-Image 官方 summary/items 格式 JSON 并接入 CLIPTextEncode。布局以百分比坐标存储，换画布尺寸无需重排；提供模板库、撤销/编组/对齐等编辑功能，支持导入官方布局草稿。需 ComfyUI 新版节点 API，开发验证环境为 ComfyUI 0.41.0/Python 3.12，不联网、无额外依赖；仅支持轴对齐矩形，生成尺寸须等于画布尺寸。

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

- 三节点拖框排版并编译官方 summary/items 布局 JSON
- 百分比坐标存储，换画布尺寸不用重排
- 模板库、编组/对齐/撤销与官方布局草稿导入导出
- 纯前端 DOM 面板 + 薄 Python 编译层，无额外依赖

## 适用场景

- 为 MOSS-Image 生成海报/封面时可视化布置元素坐标
- 把官方布局提示词 JSON 导入画布继续编辑
- 多套排版模板保存复用并纳入 Git 版本管理

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 给 MOSS-Image 用的三节点可视化排版插件：**在画布上拖框 → 编辑元素提示词 → 一键编译成模型能吃的 `summary/items` 紧凑 JSON**。不用手写坐标，换画布尺寸也不用重排。
> L7: > 纯前端 DOM 面板 + 一层薄的 Python 编译层。不联网、不装额外依赖（只用 ComfyUI 自带的 torch / numpy / Pillow）。
> L35: **要求**：ComfyUI 提供新版节点 API（`comfy_api.latest`）。开发与验证环境 = ComfyUI 0.41.0 / 前端 1.55.18 / Python 3.12。

## 星数曲线

```mermaid
xychart-beta
    title "MIKOU306/ComfyUI-MOSS-Layout-UI 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-04", "2026-12-18", "2026-12-22"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-23 21 → 2026-12-22 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a9ae8cff4d52` · [字段定义](../../DATASET.md)*
