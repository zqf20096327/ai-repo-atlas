# LuqP2/Image-MetaHub

⭐ 351 · TypeScript · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/LuqP2/Image-MetaHub) · [官网](https://imagemetahub.com) · 个人维护

**本地优先的 AI 生图整理库：按提示词/模型/相似度检索**

把本地生成输出文件夹变成可检索的桌面媒体库：读取 ComfyUI、Automatic1111、InvokeAI 等工具写入的生成元数据，支持按提示词、checkpoint、LoRA、采样器、标签过滤，并提供本地运行的视觉相似搜索（需单独下载模型，索引可暂停、可选 GPU 加速）。文件不移動、无上传、无账户。Windows 提供安装包/便携版，macOS 提供 DMG，也可从源码用 npm 运行。核心免费，生成工作流与模型管理等 Pro 功能需付费或试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按提示词、模型、LoRA、元数据检索本地生成图片
- 本地视觉相似搜索与文生图查询（实验性）
- 读取 ComfyUI/A1111/InvokeAI/Forge 等 13+ 工具的生成元数据
- 谱系追踪（img2img/inpaint/outpaint 链）与影子元数据编辑

## 适用场景

- 在海量 ComfyUI 输出文件夹里找回某张图用的提示词和参数
- 按视觉相似度整理没有元数据的图片文件
- 本地管理 checkpoints 和 LoRA 并跟踪 Civitai/Hugging Face 更新

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Image MetaHub turns your output folders into a searchable desktop library. Find an image by its prompt, model, LoRA,
> L33: **Find Similar** searches for visually related images, including files with no generation metadata. It runs locally

## 星数曲线

```mermaid
xychart-beta
    title "LuqP2/Image-MetaHub 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 340 --> 352
    line [341, 343, 344, 345, 346, 345, 344, 345, 346, 347, 348, 350, 351, 351]
```

2026-12-03 341 → 2027-01-02 351（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bbaceb5ef255` · [字段定义](../../DATASET.md)*
