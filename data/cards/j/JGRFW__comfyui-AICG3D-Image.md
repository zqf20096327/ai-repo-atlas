# JGRFW/comfyui-AICG3D-Image

⭐ 5 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/JGRFW/comfyui-AICG3D-Image) · [官网](https://github.com/JGRFW/comfyui-AICG3D-Image) · 个人维护 · 中文 README

**ComfyUI 三节点文生图工作台插件，新手直接出图**

以 ComfyUI 自定义节点形式提供的文生图工作台：加载器、提示词与尺寸、采样器三个节点连线即可出图。内置 4 套默认模型预设（Krea2 / Qwen 2.1 / Z-Image / MOSS）与 13 套 Krea2 风格模板，套用时自动写入主模型、文本编码器、VAE、LoRA 强度与推荐采样参数；支持 9 路 LoRA 搜索加载、跨 models 目录自动搜索模型文件、480p–4K 档位与 9 种宽高比。仓库不含模型权重，需自行放置模型文件；许可限定个人免费使用，禁止销售与商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三节点（加载器/提示词与尺寸/采样器）连线直接出图
- 4 套默认模型预设 + 13 套 Krea2 风格模板自动写入参数
- 9 路 LoRA 搜索加载与模型跨文件夹自动搜索
- 480p–4K 档位、9 种宽高比、倍数对齐与超分放大开关

## 适用场景

- 在 ComfyUI 里不记参数快速做文生图
- 一键套用人像、动漫、赛博、水彩等预设风格
- 自由拖入 JSON 模板扩展自己的风格库

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: **一条线、三个节点，点一下就能出图的多模型极速文生图工作台。**
> L10: AICG3D-Image 加载器 ──模型包──▶ AICG3D-Image 提示词与尺寸 ──渲染管线──▶ AICG3D-Image 采样器 ──图像──▶ 保存图像
> L15: - **三节点一体化工作台**：加载器管模型和 LoRA，提示词节点管文字与尺寸，采样器管出图和超分；三根连线零接线，界面极简，新手打开就能直接出图。

## 星数曲线

```mermaid
xychart-beta
    title "JGRFW/comfyui-AICG3D-Image 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 6
    line [3, 5]
```

2026-12-19 3 → 2026-12-20 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7fda82c0fa0` · [字段定义](../../DATASET.md)*
