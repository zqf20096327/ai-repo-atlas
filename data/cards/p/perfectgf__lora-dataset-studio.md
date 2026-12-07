# perfectgf/lora-dataset-studio

⭐ 418 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/perfectgf/lora-dataset-studio) · [官网](https://perfectgf.github.io/lora-dataset-studio/) · 组织维护

**本地浏览器端图像/视频工作室：做数据集并训练 LoRA**

LDS 把开源图像与视频模型集成到一个浏览器界面中，底层由 ComfyUI 驱动、无需节点图。功能包括参考图生成图像（本地 GPU 或 Gemini/ChatGPT/OpenRouter API）、视频片段生成、放大去水印、数据集构建与自动打标，并调用 ai-toolkit 在本地或云端（vast.ai/RunPod）训练 LoRA。Windows 提供压缩包启动，核心无需 GPU，自动打标/本地生成/训练各有显存门槛；另有会员版提供附加功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 81 个图像、视频与 LoRA 工具集成于单一界面，可互相衔接
- 从单张参考图生成 LoRA 所需镜头并自动写 caption
- Image Bank 对大文件夹打分、去重、聚类并筛选数据集
- 无配置化训练：填 ai-toolkit 设置、按数据集缩放步数并对比 checkpoint

## 适用场景

- 为自己的角色/概念/风格训练 LoRA 模型
- 批量整理和打标大量图片构建训练数据集
- 本地生成和编辑图像、生成视频片段

## 场景标签

`图像生成` `视频生成` `微调` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **One local studio for AI images and video: create, edit, upscale, animate and train, on your own PC.**
> L5: LDS puts the latest open image and video models behind one browser tab. ComfyUI runs underneath, without a node grap
> L10: - **Train your own models**: LDS builds the dataset from one photo or a big folder, writes the captions, trains the

## 星数曲线

```mermaid
xychart-beta
    title "perfectgf/lora-dataset-studio 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 307 --> 428
    line [317, 342, 350, 351, 352, 355, 357, 359, 362, 365, 382, 384, 401, 406, 408, 409, 410, 413, 415, 418]
```

2026-11-07 317 → 2026-12-07 418（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b8bc2995eb89` · [字段定义](../../DATASET.md)*
