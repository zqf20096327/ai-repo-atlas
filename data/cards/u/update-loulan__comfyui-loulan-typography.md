# update-loulan/comfyui-loulan-typography

⭐ 3 · Python · 推送 2026-12-26 · [GitHub](https://github.com/update-loulan/comfyui-loulan-typography) · 个人维护 · 中文 README

**给 ComfyUI 用户的中文艺术字与杂志封面排版节点集**

ComfyUI 的自定义节点扩展，包含 8 个可离线运行的节点与 12 个示例工作流。核心是封面工作室与排版台：提供 100 套杂志封面/海报版式，按 9 个分类和 3 种景别筛选、随机选取，接入用户图片即可排版，不依赖生图模型或 LoRA。支持 PNG/SVG 导出、Emoji 贴纸、立体字、文字变形、透明字层与色卡/色轮配色，附带思源宋体（SIL OFL 1.1 许可）。CPU 离线运行，需已有 ComfyUI 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 套杂志封面/海报版式，支持分类、景别筛选与结果内随机选取
- 8 个离线节点，可用 CPU 运行，不需要下载生图模型或 LoRA
- 排版台支持横竖排、旋转、立体字、文字变形与透明 PNG 导出
- 支持 SVG 与 Emoji 贴纸、色卡导入（HEX/RGB/HSL/HSV/CMYK）

## 适用场景

- 给生成的图片加中文标题排版
- 快速套用版式做杂志封面或海报
- 导出透明字层用于后期合成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 在 ComfyUI 里给图片加字、做海报和杂志封面，支持 PNG、SVG、Emoji 贴纸和透明字层导出。8 个节点都可以用 CPU 离线运行。
> L40: 1. 将安装包解压到 `ComfyUI/custom_nodes/`，或在 ComfyUI Manager 中搜索 `loulan-artistic-words`，核对发布者 `@update-loulan` 和版本后安装。示例 
> L154: - 使用 ComfyUI V3 节点接口。在 Windows、ComfyUI 0.50.0、前端 1.62.3 环境中，12 个示例均已在空输入目录下加载并运行通过。

## 星数曲线

```mermaid
xychart-beta
    title "update-loulan/comfyui-loulan-typography 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0be3e66beaa7` · [字段定义](../../DATASET.md)*
